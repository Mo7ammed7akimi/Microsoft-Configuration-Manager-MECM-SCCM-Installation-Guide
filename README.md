# Microsoft Configuration Manager (MECM / SCCM) Installation Guide

Step-by-step installation of a **single stand-alone primary site** using Configuration Manager current branch **2609**.

> [!NOTE]
> Version information was checked against Microsoft Learn in December 2026. Confirm the [supported versions](https://learn.microsoft.com/en-us/intune/configmgr/core/servers/manage/updates) before you start.

## Contents

1. [Lab design](#1-lab-design)
2. [Requirements](#2-requirements)
3. [Prepare Active Directory](#3-prepare-active-directory)
4. [Prepare the server](#4-prepare-the-server)
5. [Install SQL Server](#5-install-sql-server)
6. [Install the Windows ADK and ODBC driver](#6-install-the-windows-adk-and-odbc-driver)
7. [Configure WSUS](#7-configure-wsus)
8. [Install Configuration Manager](#8-install-configuration-manager)
9. [Post-installation configuration](#9-post-installation-configuration)
10. [Verify and troubleshoot](#10-verify-and-troubleshoot)

## 1. Lab design

Replace these example values with your own.

| Item | Example |
| --- | --- |
| Domain | `corp.contoso.com` (NetBIOS `CONTOSO`) |
| Domain controller | `DC01` |
| Site server | `CM01` (SQL Server on the same host) |
| Site code / name | `P01` / `Contoso Primary Site` |

```mermaid
flowchart LR
    DC01["DC01<br/>AD DS, DNS"] --- CM01["CM01<br/>Site server, SQL, MP, DP, SUP"]
    CM01 --> C["Windows clients"]
    MU["Microsoft Update"] --> CM01
```

## 2. Requirements

### Hardware (small lab, not production sizing)

| Resource | Suggested |
| --- | --- |
| CPU | 8 vCPU |
| RAM | 24 GB |
| `C:` (OS) | 100 GB |
| `D:` (SQL data, logs, TempDB) | 150 GB |
| `E:` (ConfigMgr, content, WSUS) | 300 GB |

For production, use Microsoft's sizing guidance and separate the SQL volumes.

### Software

| Component | Version |
| --- | --- |
| Windows Server | 2022 or 2025 |
| SQL Server (64-bit) | 2019 CU5+, 2022, or 2025. 2017 CU2+ is the minimum |
| Windows ADK + WinPE add-on | 10.1.26100.9457 (September 2026) |
| ODBC Driver for SQL Server | 18.6.2.1 |
| Configuration Manager | 2609 baseline media |

Get the baseline media from the Volume Licensing portal or Visual Studio Subscriptions. Evaluation Center media may be an older version; if so, install it and then update in the console.

> [!IMPORTANT]
> The first 2609 update was withdrawn and replaced on December 11, 2026. Read [KB2377842](https://learn.microsoft.com/en-us/intune/configmgr/hotfix/2609/2377842) before installing, and check **Updates and Servicing** afterwards.

### Accounts

| Account | Purpose | Rights |
| --- | --- | --- |
| `CONTOSO\cm-admin` | Runs setup | Local admin on `CM01`, SQL `sysadmin` |
| `CONTOSO\svc-sql` | SQL Server service | Standard domain user |
| `CONTOSO\svc-cmpush` | Client push | Local admin on client devices only |
| `CONTOSO\svc-cmnaa` | Network access (only if needed for OSD) | Standard domain user |

Never make these service accounts Domain Admins.

## 3. Prepare Active Directory

### 3.1 Create the System Management container

On `DC01`, in an elevated PowerShell session:

```powershell
Import-Module ActiveDirectory
$system = "CN=System,$((Get-ADDomain).DistinguishedName)"
New-ADObject -Type Container -Name "System Management" -Path $system
```

If it already exists, keep it and continue.

### 3.2 Grant the site server permissions

```powershell
$dn = "CN=System Management,$system"
dsacls $dn /G 'CONTOSO\CM01$:GA' /I:T
```

This gives the `CM01` computer account full control of the container and everything below it. Join `CM01` to the domain first, so the account exists.

### 3.3 Extend the schema (once per forest)

Sign in with a **Schema Admins** account and run this from the installation media:

```cmd
\SMSSETUP\BIN\X64\extadsch.exe
```

Check `C:\ExtADSch.log` for a success message.

## 4. Prepare the server

Join `CM01` to the domain, assign a static IP, and install Windows updates.

### 4.1 Install roles and features

```powershell
Install-WindowsFeature RDC, BITS, Web-Server, Web-ISAPI-Ext, Web-Windows-Auth,
    Web-Metabase, Web-WMI, UpdateServices-Services, UpdateServices-DB `
    -IncludeManagementTools
Restart-Computer
```

### 4.2 Open firewall ports

```powershell
$rules = @{
    "SQL Server"         = 1433
    "SQL Service Broker" = 4022
    "HTTP"               = 80
    "HTTPS"              = 443
    "WSUS"               = 8530,8531
    "Client notification"= 10123
}
foreach ($r in $rules.GetEnumerator()) {
    New-NetFirewallRule -DisplayName "CM - $($r.Key)" -Direction Inbound `
        -Protocol TCP -LocalPort $r.Value -Action Allow -Profile Domain
}
```

### 4.3 Keep ConfigMgr off unwanted drives

Create an empty file named `NO_SMS_ON_DRIVE.SMS` in the root of `C:` and `D:`.

```powershell
"C:\","D:\" | ForEach-Object { New-Item "$_\NO_SMS_ON_DRIVE.SMS" -ItemType File }
```

Also configure the [recommended antivirus exclusions](https://learn.microsoft.com/en-us/troubleshoot/mem/configmgr/setup-migrate-backup-recovery/recommended-antivirus-exclusions).

## 5. Install SQL Server

1. Run SQL Server setup and choose **New stand-alone installation**.
2. Select **Database Engine Services** only.
3. Use the default instance (`MSSQLSERVER`).
4. Set the Database Engine service account to `CONTOSO\svc-sql`.
5. Set the collation to **`SQL_Latin1_General_CP1_CI_AS`**.
6. Choose **Windows authentication**, and add `CONTOSO\cm-admin` as a SQL administrator.
7. Put data, log, and TempDB files on `D:`.
8. Install the latest supported cumulative update.
9. In SQL Server Configuration Manager, confirm TCP/IP is enabled on port **1433**.

Install SQL Server Management Studio, then limit SQL memory. These values suit the 24 GB lab:

```sql
EXEC sp_configure 'show advanced options', 1; RECONFIGURE;
EXEC sp_configure 'min server memory (MB)', 8192;
EXEC sp_configure 'max server memory (MB)', 16384;
RECONFIGURE;
```

Register the SQL Server SPNs (run as a domain admin):

```cmd
setspn -S MSSQLSvc/CM01.corp.contoso.com:1433 CONTOSO\svc-sql
setspn -S MSSQLSvc/CM01.corp.contoso.com CONTOSO\svc-sql
```

Restart the SQL Server service.

SQL Server Reporting Services is only needed if you add a reporting services point. You can install it later.

## 6. Install the Windows ADK and ODBC driver

1. Download both installers from [Microsoft's ADK page](https://learn.microsoft.com/en-us/windows-hardware/get-started/adk-install).
2. Install the **ADK** with **Deployment Tools** and **User State Migration Tool (USMT)**.
3. Install the matching **Windows PE add-on**.
4. Apply any ADK servicing patch listed on the download page.
5. Install **Microsoft ODBC Driver 18.6.2.1 for SQL Server** (x64).
6. Restart the server.

## 7. Configure WSUS

Run the WSUS post-install task. **Do not** run the WSUS configuration wizard; if it opens, cancel it.

```powershell
New-Item E:\WSUS -ItemType Directory
& "C:\Program Files\Update Services\Tools\wsusutil.exe" postinstall `
    SQL_INSTANCE_NAME="CM01.corp.contoso.com" CONTENT_DIR="E:\WSUS"
```

Then, in **IIS Manager > Application Pools > WsusPool > Advanced Settings**:

- Set **Queue Length** to `2000`.
- Set **Private Memory Limit** to `0` (unlimited), or a high value suited to your RAM.

## 8. Install Configuration Manager

Sign in to `CM01` as `CONTOSO\cm-admin`.

### 8.1 Run the prerequisite checker

```cmd
\SMSSETUP\BIN\X64\prereqchk.exe /LOCAL
```

Fix all errors and review warnings. Results are logged to `C:\ConfigMgrPrereq.log`.

### 8.2 Run setup

1. Run `splash.hta` from the media and select **Install**.
2. Choose **Install a Configuration Manager primary site**. Leave the typical stand-alone option **unchecked** so you can set the options below.
3. Enter your product key, or choose the evaluation edition. Accept the license terms.
4. Download the prerequisite files to a folder such as `E:\CMPrereqs`.
5. Select server and client languages.
6. Enter site code `P01`, site name `Contoso Primary Site`, and an installation folder such as `E:\ConfigMgr`.
7. Choose **Install the primary site as a stand-alone site**.
8. Enter SQL Server `CM01.corp.contoso.com`, a blank instance name, database `CM_P01`, and Service Broker port `4022`.
9. Set the database file paths on `D:`.
10. Install the SMS Provider on `CM01`.
11. Choose your client communication security. HTTPS with PKI or Enhanced HTTP is preferred over plain HTTP.
12. Install a **management point** and **distribution point** on `CM01`.
13. Set up the **service connection point** in online mode.
14. Review the summary, pass the prerequisite check, and select **Begin Install**.

Monitor `C:\ConfigMgrSetup.log` until setup reports completion.

## 9. Post-installation configuration

### 9.1 Update the site

Go to **Administration > Updates and Servicing**, select **Check for updates**, and install any applicable update or hotfix.

### 9.2 Enable discovery

In **Administration > Hierarchy Configuration > Discovery Methods**, configure:

- Active Directory System Discovery (target only the OUs you manage)
- Active Directory User and Group Discovery
- Active Directory Forest Discovery

### 9.3 Create boundaries and a boundary group

1. Under **Hierarchy Configuration > Boundaries**, add an IP address range or AD site.
2. Create a boundary group and add the boundary.
3. On **References**, enable site assignment to `P01` and add `CM01` as a site system.

### 9.4 Add the software update point

1. **Administration > Site Configuration > Servers and Site System Roles**.
2. Right-click `CM01` > **Add Site System Roles** > **Software update point**.
3. Use ports `8530` and `8531`.
4. Select only the products, classifications, and languages you need.
5. Synchronize from **Software Library > Software Updates > All Software Updates**.

### 9.5 Deploy the client

1. In **Hierarchy Settings**, set client approval to manual or to automatic for trusted domains. Do not approve all computers automatically.
2. Under **Sites > Client Installation Settings > Client Push Installation**, add `CONTOSO\svc-cmpush`.
3. Disable NTLM fallback for client push.
4. Push the client to one test device before rolling out widely.

Client devices need file and printer sharing and WMI allowed inbound from the site server.

### 9.6 Configure backups

Enable **Sites > Site Maintenance > Backup Site Server**, or back up the database with SQL Server. Store backups off the server and test a restore.

## 10. Verify and troubleshoot

In **Monitoring > System Status**, check that **Site Status** and **Component Status** are healthy.

| Area | Log | Location |
| --- | --- | --- |
| Site setup | `ConfigMgrSetup.log` | `C:\` on site server |
| Management point | `MPSetup.log`, `mpcontrol.log` | `<ConfigMgr>\Logs` |
| Content distribution | `distmgr.log` | `<ConfigMgr>\Logs` |
| Software update point | `WCM.log`, `wsyncmgr.log` | `<ConfigMgr>\Logs` |
| Client push | `ccm.log` | `<ConfigMgr>\Logs` |
| Client install | `ccmsetup.log` | `C:\Windows\ccmsetup\Logs` on client |

| Problem | Check |
| --- | --- |
| Site not publishing to AD | Permissions on the System Management container |
| SQL connection fails | SPNs, port 1433, firewall, `sysadmin` rights |
| WSUS sync fails | `WCM.log`, proxy settings, WsusPool memory |
| Client has no site | Boundaries and boundary group references |

Use **CMTrace**, included with Configuration Manager, to read logs.

## References

- [Configuration Manager documentation](https://learn.microsoft.com/en-us/intune/configmgr/)
- [What's new in version 2609](https://learn.microsoft.com/en-us/intune/configmgr/core/plan-design/changes/whats-new-version-2609)
- [Supported SQL Server versions](https://learn.microsoft.com/en-us/intune/configmgr/core/plan-design/configs/support-for-sql-server-versions)
- [Windows ADK support](https://learn.microsoft.com/en-us/intune/configmgr/core/plan-design/configs/support-for-windows-adk)

---

*This is a community guide and is not affiliated with Microsoft. Test in a lab before using in production.*
