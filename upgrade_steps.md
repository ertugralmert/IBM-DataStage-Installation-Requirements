
# Updating IBM InfoSphere Information Server, Version 11.7 and its product modules

*Use these instructions to use the Update Installer to install patches, fixes, fix packs, and updates to InfoSphere® Information Server and its product modules.*&#x20;

## Contents

* Package downloads
* Update packages
* File locations
* Installation process overview
* Preparing to install
* Installing a new version of the Update Installer before installing an update, fix, or patch
* Installing an update package (fix pack, patch, or update)
* Installing multiple updates
* Post-installation backup
* Uninstalling a fix or update
* Known problems
* `installUpdates` command syntax&#x20;

---

## Package downloads

Visit **Fix Central** to download the packages you want to apply (IBM.com user ID required). In **Select product** tab, use:&#x20;

| Field                              | Value                                                      |
| ---------------------------------- | ---------------------------------------------------------- |
| Product Group                      | Information Management                                     |
| Select from Information Management | InfoSphere Information Server                              |
| Installed Version                  | Your currently installed version/fix pack                  |
| Platform                           | Target platform (repeat per platform in multi-tier setups) |

Click **Continue** and follow the wizard to find/download packages.&#x20;

## Update packages

Update packages may contain patches, fixes, fix packs, or updates and can target all OSes, multiple OSes, or a single OS.&#x20;

---

## File locations

### Product installation (default)

* **Linux/UNIX:** `/opt/IBM/InformationServer`
* **Windows:** `C:\IBM\InformationServer`&#x20;

### Update Installer (default)

* **Linux/UNIX:** `/opt/IBM/InformationServer/Updates/bin`
* **Windows:** `C:\IBM\InformationServer\Updates\bin`

> Ensure you obtain the **latest** Update Installer (see steps below).&#x20;

### Installation log files

* **Linux/UNIX:** `/opt/IBM/InformationServer/Updates/UpdatePackageName`
* **Windows:** `C:\IBM\InformationServer\Updates\UpdatePackageName`&#x20;

---

## Installation process overview

1. **Preparing to install the update** (download package, full backup, disable firewalls/AV, etc.).
2. **Installing an update package** on applicable computers in this order: **Services tier → Engine tier → Client tier**. (You do **not** install on repository-only hosts.)
3. **Monitoring the installation** (wizard or logs).
4. **Single computer vs distributed**: run tier-specific steps on the computers hosting those tiers; when multiple tiers are on one host, the installer applies in the proper order automatically.
5. Some steps are OS-specific and noted as such.&#x20;

---

## Preparing to install

> **Note:** WebSphere Application Server Liberty Profile has no admin/user IDs; skip WebSphere-specific actions/parameters in that case.&#x20;

1. **Use the latest Update Installer for 11.7.**

   * Verify latest version at: `https://www.ibm.com/support/pages/node/6574447`.
   * Check installed version:

     * **Linux/UNIX:**

       ```bash
       /opt/IBM/InformationServer/Updates/bin/installUpdates -version
       ```
     * **Windows:**

       ```bat
       C:\IBM\InformationServer\Updates\bin\installUpdates.exe -version
       ```
   * If not current, **update the Update Installer on all IISR hosts**.&#x20;
2. **Download the update package** to:

   * **Linux/UNIX:** `/opt/IBM/InformationServer/Updates/Downloads`
   * **Windows:** `C:\IBM\InformationServer\Updates\Downloads`
     Read the package Readme/release notes before installing.&#x20;
3. **HA setups:** disable HA heartbeat or remove engine/services resources from HA group to prevent premature restarts.&#x20;
4. **Full backup** of InfoSphere Information Server, including **metadata repository DB** and **analysis DB (if any)**. (Critical in Windows HA: you must restore to pre-update state on primary before patching backup.) Some updates cannot be uninstalled—backup is essential.&#x20;
5. **Disable firewall and antivirus** on all tiers (re-enable after install).&#x20;
6. **WebSphere ND clusters (services tier):** ensure **file synchronization** enabled and **interval = 1 minute** for each node agent (Admin Console → System administration → Node agents → *agent* → File synchronization service). Restart node agents/cluster if changes were made.&#x20;
7. **Verify admin accounts** are valid/active:

   * **Services tier:** `isadmin` (InfoSphere admin), `wasadmin` (WebSphere ND admin).
   * **Repository tier:** `xmeta` (DB owner), DB admin as required by update.
     Ensure usernames/passwords meet naming restrictions and can log in; see vendor docs for changing passwords as needed.&#x20;
8. **Temp directory and space:**

   * **AIX/Linux:** `/tmp`
   * **HP-UX/Solaris:** `/var/tmp`
   * **Windows:** `%temp%`
     **\~2.5 GB** required. Optionally redirect **\~1.5 GB** via `InformationServer/Updates/.jvm_args` with:

   ```
   -Djava.io.tmpdir=installation_program_tempdir
   ```

   If `/tmp` lacks space, run installer with `-force` to ignore the temp space check (only if that’s the sole error). Keep logs until installation is verified.&#x20;

---

## Installing a new version of the Update Installer (before applying updates)

1. Download latest package: `https://www.ibm.com/support/pages/node/6574447`.
2. Extract into a **new, empty** temp directory.
3. Run the platform script from that directory:

   * **Linux/UNIX:** `./updateImage.sh`
   * **Windows:** open **elevated** cmd, then `updateImage.bat`
     When prompted, provide `_uninstall` directory:
   * **Linux/UNIX:** `/opt/IBM/InformationServer/_uninstall`
   * **Windows:** `C:\IBM\InformationServer\_uninstall`
     On success, the installation instance is updated.&#x20;

---

## Installing an update package (fix pack, patch, or update)

### Pre-steps

* If using **Pack for SAP BW/R/3 (engine tier)**, stop SAP listeners (see IBM doc `swg21409098`).
* Ensure InfoSphere is running (services/engine tiers).
* **Disable** any **Information Services Director** deployed applications via **InfoSphere console**:
  `OPERATE → Deployed Information Services Applications → Edit → Disable`. Do **not** re-enable until both services & engine tiers are updated.
* **Stop scheduled tasks** (reports, log purges, etc.).

  * **11.7.1.1+**: use **InfoSphere console** to create an unfiltered **Scheduling View**, then stop all **STARTED** tasks.
  * **11.7.1.0 and earlier**: do this in the **Web console** under **Administration → Scheduling Management/Scheduling Views**.
* **Increase Inactive Session Timeout to 7200s (120 min)** (services tier):

  * **11.7.1.1+ (new Web console)**: `Session Management → Session Monitor → Inactive Session Timeout = 7200`.
  * **11.7.1.0- (old Web console)**: `Administration → Session Management → Active Sessions → Global Session Properties → 7200`.
* Ensure **no jobs running**; unschedule any **external tool** jobs on these hosts.
* **Client tier:** close all clients.
* **Services/engine tiers:** ensure all clients (incl. browser clients) and external apps are shut down for the duration.&#x20;

### Start the installation

#### Windows (all tiers)

1. Log in as an **Administrator** (ideally same user that installed IISR).
2. Open an **elevated** Command Prompt.
3. From `C:\IBM\InformationServer\Updates\bin` run one of:

   * **Wizard (GUI):**

     ```bat
     installUpdates.exe
     ```
   * **Console:**

     ```bat
     installUpdates.exe -console
     ```
   * **Non-interactive example:**

     ```bat
     installUpdates.exe -installLocation C:\IBM\InformationServer ^
       -patchPackage C:\IBM\InformationServer\Updates\Downloads\UpdatePackageName ^
       -user isadmin -password isadminpassword ^
       -wasadmin WebSphereUsername -waspassword WebSpherePassword ^
       -console -verbose
     ```

   Use `-wasadmin/-waspassword` **only** if using WebSphere ND.&#x20;

#### Linux/UNIX

1. Log in as **root** (unrestricted).
2. Set:

   ```bash
   umask 022
   ulimit -n 10240
   ```
3. From `/opt/IBM/InformationServer/Updates/bin` run one of:

   * **Wizard (GUI):**

     ```bash
     ./installUpdates
     ```
   * **Console:**

     ```bash
     ./installUpdates -console
     ```
   * **Non-interactive example (single line):**

     ```bash
     ./installUpdates -installLocation /opt/IBM/InformationServer -patchPackage /opt/IBM/InformationServer/Updates/Downloads/UpdatePackageName -user isadmin -password isadminpassword -console -verbose -wasadmin WebSphereUsername -waspassword WebSpherePassword
     ```

   Use `-wasadmin/-waspassword` **only** with WebSphere ND.&#x20;

### Monitor & wrap-up

* Monitor progress in GUI or via **log files** (console mode).
* After completion, `InformationServer/Version.xml` **History** is updated.
* **Client tier:** verify client apps start/run correctly.
* **Windows active-passive HA:**

  1. Failover to backup. 2) Delete installation dir on shared storage. 3) Restore **pre-updated** backup from earlier step. 4) Repeat update from backup server with same users/paths. 5) After verification, switch back to primary.
* **Restart scheduled tasks** (use console/Web console depending on 11.7.x version) and **re-enable** Information Services Director apps.
* **SAP packs:** restart SAP R/3 listeners (`swg21409098`).&#x20;

---

## Installing multiple updates (GUI mode required)

* Read each update’s Readme.
* Ensure latest Update Installer is installed.
* Start Update Installer (GUI), then on **Patch Packages** screen click **Add package** for each update.
* Click **Next** to **merge** updates (installer enforces dependencies), then proceed to install.
* On **Preinstallation Summary for the Current Computer**, review name/description and finish.&#x20;

---

## Post-installation backup

Perform a **complete backup** of the installation to ensure recoverability. (See your environment’s detailed backup/restore guide.)&#x20;

---

## Uninstalling a fix or update

* **Fix packs cannot be uninstalled.** Some fixes/updates can; check the package Readme.
* Uninstall only in **reverse order** (latest first). Installing a fix pack or a non-removable update prevents uninstalling previous items.
* List installed updates:

  * **Linux/UNIX:** `/opt/IBM/InformationServer/_uninstall/versionInfo`
  * **Windows:** `C:\IBM\InformationServer\_uninstall\versionInfo`
    Sample output shows `patchName` / `installerId` (not the file names).
* Uninstall via **console mode** with `-rollback` and the **patch name**. Residual files may remain; they don’t affect functionality.&#x20;

---

## Known problems

See **IBM Support Portal** and the **Known Problems** section of InfoSphere Information Server 11.7 release notes (APARs/technotes).&#x20;

---

## `installUpdates` command syntax

### Linux/UNIX — install

```bash
installUpdates -installLocation installLocation -patchPackage UpdatePackageName \
  [-user username] [-password userpassword] \
  [-wasadmin wasadminusername] [-waspassword waspassword] \
  [-console] [-https installerPort] [-verbose] [-secure] \
  [-version] [-usage] [-list] [-acceptLicense] [-collect] [-log] \
  [-dbadmin dbadminusername] [-dbpassword dbadminpassword] [-force]
```

### Windows — install

```bat
installUpdates.exe -installLocation installLocation -patchPackage UpdatePackageName ^
  [-user username] [-password userpassword] ^
  [-wasadmin wasadminusername] [-waspassword waspassword] ^
  [-console] [-https installerPort] [-verbose] [-secure] ^
  [-version] [-usage] [-list] [-acceptLicense] [-collect] [-log] ^
  [-dbadmin dbadminusername] [-dbpassword dbadminpassword] [-force]
```

### Linux/UNIX — uninstall

```bash
installUpdates -installLocation installLocation -rollback UpdatePackageName \
  [-user username] [-password userpassword] \
  [-wasadmin wasadminusername] [-waspassword waspassword] \
  [-console] [-verbose]
```

### Windows — uninstall

```bat
installUpdates.exe -installLocation installLocation -rollback UpdatePackageName ^
  [-user username] [-password userpassword] ^
  [-wasadmin wasadminusername] [-waspassword waspassword] ^
  [-console] [-verbose]
```

### Display usage

```bash
# Linux/UNIX
./installUpdates -usage
```

```bat
:: Windows
installUpdates.exe -usage
```

### Parameters (summary)

* **`-rollback patchName`** — Uninstall a fix/update by patch name.
* **`-installLocation`** — Absolute IISR install path.
* **`-patchPackage`** — For install: absolute path to update package file; for uninstall: installed patch name.
* **`-user/-password`** — InfoSphere admin credentials.
* **`-wasadmin/-waspassword`** — WebSphere ND admin credentials (services tier only).
* **`-console`** — Run without GUI.
* **`-https installerPort`** — GUI browser port (default 8443).
* **`-verbose`** — Trace mode (console + log).
* **`-secure`** — Prompt for GUI access password.
* **`-version`** — Show Update Installer version and exit.
* **`-list`** — List installed fixes/fix packs/updates.
* **`-acceptLicense`** — Auto-accept license agreements.
* **`-collect`** — Collect install info to `isdump-os-timestamp.zip`.
* **`-dbadmin/-dbpassword`** — DB2 admin creds if required (defaults: `db2inst1` on Linux/UNIX, `db2admin` on Windows).
* **`-force`** — Force reinstallation.
* **`-installES DockerImagePath`** — Optionally upgrade Information Server Enterprise Server (ISES) from Docker image path.&#x20;

---

