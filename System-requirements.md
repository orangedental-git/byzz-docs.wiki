<!-- ignoreareastart -->
# Table of contents
1. [System requirements as of version 11.0.0](#system-requirements-as-of-version-1100)
1. [System requirements for older versions](#system-requirements-for-older-versions) <!-- -->
1. [General requirements and notes](#general-requirements-and-notes)
1. [Terminal server requirements](#terminal-server-requirements)
1. [Requirements for clinic installations](#requirements-for-clinic-installations)
1. [General information for system administrators](#general-information-for-system-administrators)
<!-- ignoreareaend -->

<!--
===============================================================================
VERSION 11.0.0
===============================================================================
-->
# System requirements as of version 11.0.0

## Operating system
* Desktop operating system: **[Windows 10](https://en.wikipedia.org/wiki/Windows_10) (64 bit only), [11](https://en.wikipedia.org/wiki/Windows_11)**
* Server operating system: **[Windows 2016](https://en.wikipedia.org/wiki/Windows_Server_2016), [2019](https://en.wikipedia.org/wiki/Windows_Server_2019), [2022](https://en.wikipedia.org/wiki/Windows_Server_2022), [2025](https://en.wikipedia.org/wiki/Windows_Server_2025)**

**Notes**
* The software cannot be installed on an operating system where only applications from the Microsoft/Windows Store can be added (e.g. [Windows 10 S](https://support.microsoft.com/en-us/windows/windows-10-and-windows-11-in-s-mode-faq-851057d6-1ee9-b9e5-c30b-93baebeebc85) which is used on the Microsoft Surface Go for example).
* Operating system should be kept up to date as far as possible (latest released patches/updates). More information: [https://learn.microsoft.com/en-us/windows/release-health/](https://learn.microsoft.com/en-us/windows/release-health/).
* Operation on non-native Microsoft Windows systems (e.g., in virtual or emulated environments) is generally possible. Please note that occasional technical limitations (e.g., performance, RAM) may occur and additional administrative effort may be required. Examples of non-native systems: Hyper V, VMware, Parallels, VirtualBox, Wine.

## Minimum requirements
* 8 GB of RAM
* Dual Core CPU
* `DirectX 11.1` graphics card with `2 GB`
  * **AMD:** [Radeon R300 series](https://en.wikipedia.org/wiki/Radeon_300_series) or higher
  * **NVIDIA:** [GeForce 900 series](https://en.wikipedia.org/wiki/GeForce_900_series) or higher
  * **Intel:** [Skylake microarchitecture](https://en.wikipedia.org/wiki/Skylake_(microarchitecture)) or higher
* Screen resolution: 1280x1024
* Client installation: 2 GB free hard disk space
* Client-Server installation: 500 GB of free disk space (depends on the size of the software package purchased, the number of patients, and the type of data). If the patient data is outsourced to another storage system (e.g. [NAS](https://en.wikipedia.org/wiki/Network-attached_storage)), the server requires a minimum of 4 GB of free disk space.

## Recommended equipment
* 16 GB RAM or more
* Quad Core CPU or better
* `DirectX 11.2` graphics card with 4 GB or more
* Screen resolution: 1920x1080 (Full-HD) or more
* SSD hard disk
* Sufficient storage space to store patient data for the next few years

<!-- ignoreareastart -->
# System requirements for older versions

<!--
===============================================================================
VERSION 10.2.142
===============================================================================
-->
<details>
<summary>System Requirements as of 10.2.142</summary>

## Operating System
* Desktop Operating System: **Windows 8.1, 10, 11** (32 and 64 bit) - Please note: under 64 bit, `not` all hardware drives are possible.
* Server operating system: **Windows Server 2012, 2016, 2019, 2022**.

## Minimum requirements:
### Client
* 4 GB RAM
* 2 GB of free hard disk space
* Dual Core CPU
* `DirectX 10` graphics card with 512 MB
* **ATI/AMD:** Radeon HD 4650 and higher
* **NVIDIA:** 8000 series (8400 GS and higher), 9000 series (9400 GT and higher), or higher series
* Screen resolution: 1280x720

### Server
* 4 GB RAM
* 500 GB of free disk space (depends on the size of the software package purchased, the number of patients, and the type of data). If the patient data is outsourced to another storage system (e.g. NAS), the server requires a minimum of 4 GB of free disk space.
* Dual Core CPU

## Recommended equipment:
### Client
* Quad Core CPU or better
* `DirectX 11` graphics card with 2 GB or more
* Screen resolution: 1920x1080 (Full-HD)
* SSD hard disk

### Server
* Quad Core CPU or better
* SSD hard disk
* Image server (NAS) optional
---
</details>

<!--
===============================================================================
VERSION 10.2.121
===============================================================================
-->
<details>
<summary>System Requirements as of 10.2.121</summary>

## Operating System
* Desktop OS: **Windows 8.1, 10** (32 and 64 bit) - Please note: under 64 bit, `not` all hardware drives are possible.
* Server operating system: **Windows Server 2012, 2016, 2019**.

## Minimum requirements
### Client
* 4 GB RAM
* 2 GB of free hard disk space
* Dual Core CPU
* `DirectX 10` graphics card with 512 MB
* **ATI/AMD:** Radeon HD 4650 and higher
* **NVIDIA:** 8000 series (8400 GS and higher), 9000 series (9400 GT and higher), or higher series
* Screen resolution: 1280x720

### Server
* 4 GB RAM
* 500 GB of free disk space (depends on the size of the software package purchased, the number of patients, and the type of data). If the patient data is outsourced to another storage system (e.g. NAS), the server requires a minimum of 4 GB of free disk space.
* Dual Core CPU

## Recommended equipment
### Client:
* Quad Core CPU or better
* `DirectX 11` graphics card with 2 GB or more
* Screen resolution: 1920x1080 (Full-HD)
* SSD hard disk

### Server
* Quad Core CPU or better
* SSD hard disk
* Image server (NAS) optional
---
</details>

<!--
===============================================================================
VERSION 10.2.89
===============================================================================
-->
<details>
<summary>System requirements as of 10.2.89</summary>

## Operating System
* Desktop Operating System: **Windows 7 Service Pack 1, 8.1, 10** (32 and 64 bit) - Please note: under 64 bit, `not` all hardware drives are possible.
* Server operating system: **Windows Server 2008 R2, 2012, 2016**

**Caution**: Certain functionalities in Windows 7 / Server 2008 R2 are limited with respect to newer processors. This concerns in particular Windows Update as well as newer .NET installations as also required by the software. Therefore, the software cannot be installed under Windows 7 / Server R2 if processors of the following type were used:
  + Intel processor "Intel Core" seventh generation (or newer).
  + AMD processor "Bristol Ridge" of the seventh generation (or newer)
  + Qualcomm processor "8996" or newer generation.

## Minimum Requirements
### Client
* 4 GB of RAM
* 2 GB free hard disk space
* Dual Core CPU
* `DirectX 10` graphics card with 512 MB
* **ATI/AMD:** Radeon HD 4650 and higher
* **NVIDIA:** 8000 series (8400 GS and higher), 9000 series (9400 GT and higher), or higher series
* Screen resolution: 1280x720

### Server
* 4 GB RAM
* 500 GB of free disk space (depends on the size of the software package purchased, the number of patients, and the type of data). If the patient data is outsourced to another storage system (e.g. NAS), the server requires a minimum of 4 GB of free disk space.
* Dual Core CPU

## Recommended equipment
### Client
* Quad Core CPU or better
* `DirectX 11` graphics card with 2 GB or more
* Screen resolution: 1920x1080 (Full-HD)
* SSD hard disk

### Server
* Quad Core CPU or better
* SSD hard disk
* Image server (NAS) optionally possible
</details>

---
<!-- ignoreareaend -->

<!--
===============================================================================
Common
===============================================================================
-->
# General requirements and notes

## Network in server / client operation.

### Technical requirements
1 GBit or higher.

### Topology and access rights
Although the software can be operated in many network constellations, this can be quite complex in terms of access rights for various configurations.

We generally recommend operating the software within a pure domain network. Networks with workgroups or mixed networks (including NAS and [Docker](https://en.wikipedia.org/wiki/Docker_(software)) use) are possible, but it must be noted that orangedental only provides a limited warranty for this and that significant manual effort may be required. Outside of domain networks, the same users must be created on the server / client / NAS who have the corresponding rights.

By default, the Server Service is operated as a `Network Service` belonging to the `Authenticated Users` group. In workgroups (also when using a NAS), this may have to be changed to a specific user with appropriate access rights, as this service, like every client, requires access to the data path.

## Printers
Supports all Microsoft Windows compatible printers and DICOM printers.

<!--
===============================================================================
Terminal server
===============================================================================
-->
# Terminal server requirements
If you plan to run the software on a terminal server, the following additional requirements must be met for operation:

## Server requirements
- Sufficient memory for the possible number of sessions (PCs connected simultaneously).
- Terminal server role installed and also sufficient number of possible users licensed (CAUTION! Potentially high costs).
- Shares and accessibility in the network of the practice available.
- Installed as a single-user version (client + server) and sufficient users licensed (it makes sense to have the same number of sessions as purchased from the terminal server).
- If a terminal-capable PVS is used, it must be checked whether the access permissions to the VDDS_MMI.ini in the Windows directory of the terminal server are also set correctly for remote desktop operation.

## Prerequisites client
- Terminal program installed, e.g. Remote Desktop Connection (standard for Windows systems).
- Access to the network of the practice and sufficient authorizations of the logged-in user.

## Procedure for a terminal session
You connect to the corresponding terminal server and your server session screen is displayed via the terminal program, allowing you to start the software as normal. If you are using a terminal-capable PVS, you can call the patient via PVS in the software just as you would with a regular PC.

For each terminal connection, a session with its own memory is created in the server. The terminal capability allows the software to be started more than once on the same PC. The individual sessions are separated, so that one normally does not notice how many users are currently working with the program.

If there are extreme delays in the operation of the software and the additional programs, the main memory or the core number of the processors of the server may be too small.

<!--
===============================================================================
Clinic
===============================================================================
-->
# Requirements for clinic installations

## Operating system
[Microsoft Windows Server 2019](https://en.wikipedia.org/wiki/Windows_Server_2019) or higher.

## Database
If Microsoft SQL is to be used instead of the supplied PostgreSQL:

[Microsoft SQL Server 2019](https://en.wikipedia.org/wiki/Microsoft_SQL_Server) or higher.

<!--
===============================================================================
General information for system administrators
===============================================================================
-->
# General information for system administrators
Anti-virus programs can sometimes be very aggressive. Unfortunately, it can therefore not always be ruled out that even files of the database or the program are not moved to quarantine. Furthermore, depending on the virus scanner, performance may also be impaired.

## Exceptions
We recommend adding exceptions to the following directories

| Folder | Content | Client | Server
| - | - | :-: | :-: |
| **C:\ProgramData\byzz nxt** | Local settings and log files of the software | x | x |
| **C:\Program Files\byzz nxt** | Program files of the software | x | x |
| **C:\Program Files\PostgreSQL\15\bin** | Program files of Postgres |  | x |
| **C:\PostgresDB\15\Data** | Database files of Postgres |  | x |
| **C:\byzznxtData** | Documents and images of the software |  | x |

Please note that these are the default paths and you may have to adapt them for your system.

## Data backup
With byzz Maintenance you can make backups of all relevant data. If you want to make backups yourself, the last two directories in the table above belong in the backup process:

| Directory | Contents |
| - | - |
| **C:\PostgresDB\15\Data** | Database files of Postgres. These in turn contain, among other things, all patient data, information on all documents (images) and their assignments, information on the views, etc...  |
**C:\byzznxtData** | Documents and images of the software. Thumbnails are also saved here (are newly created if not available). |