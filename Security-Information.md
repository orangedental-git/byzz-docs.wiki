# General

As with any other software, byzz should only be run on a secure practice network. Furthermore, the server installation of byzz should run on dedicated servers to which only designated persons have access.

# System and network environment

## Up-to-date systems
Server and client operating systems should be regularly updated with the latest Windows updates and security patches.

## Network protection
The server system should be protected by a firewall. Only the ports required for software communication should be open.
The PostgreSQL port should not be accessible to clients or external systems (exceptions apply only to multi-site installations with a secure connection).

## Virus protection
Up-to-date antivirus or endpoint security solutions should be used on all systems.

## Exceptions for virus scanners
Anti-virus programs can sometimes be very aggressive. Unfortunately, it cannot always be ruled out that even files from the database or the program may be moved to quarantine. Furthermore, depending on the virus scanner, performance may also be impaired.

We recommend adding exceptions to the following directories as needed:

| Directory | Contents | Client | Server
| - | - | :-: | :-: |
| **C:\ProgramData\byzz nxt** | Local settings and log files of the software. | x | x |
| **C:\Program Files\byzz nxt** | Software program files. | x | x |
| **C:\Program Files\PostgreSQL\18\bin** | Postgres program files. |  | x |
| **C:\PostgresDB\18\Data** | Contains Postgres database files. |  | x |
| **C:\byzznxtData** | Software documents and images. |  | x |

Please note that these are the default paths and you may need to adjust them for your system.

## Remote access
Remote access to the server should only be via secure connections (e.g., VPN). Orangedental employees normally use the TeamViewer remote maintenance software supplied with byzz and only switch to other software in special cases.

# Benutzerkonten und Berechtigungen

## Role and rights concept
Usr accounts should be assigned according to the principle of minimum rights. Administrative rights should be limited to what is necessary. In byzz, you will find the relevant management options in the Practice Management tab of the settings.

## Password policies
Passwords should be strong and unique and should be changed regularly. Passwords for system or database accounts should not be shared or stored in plain text. A detailed description of how to change the database password can be found at the end of this document.

# Data backup

## Regular backups
Regular, automated backups of the database should be created. The backups should be stored on a separate, protected system and, ideally, checked for recoverability. 

You can use the configurator to back up all relevant data. If you want to perform backups yourself, the following directories should be included in the backup process:

| Directory | Content |
| - | - |
| **C:\PostgresDB\18\Data** | Contains Postgres database files. These files contain all patient data, information on all documents (images) and their assignments, information on views, etc.  |
| **C:\byzznxtData** | Documents and images. Thumbnails are also stored here (they are regenerated if they do not exist). |

# Database

## System changes
Changes to the database configuration should only be made by the manufacturer or authorized technical personnel.

## Changing the password of the PostgreSQL database user
You can change the password for the database user at any time as described below:

### Changing the password in pgAdmin
* Open pgAdmin4.
* Expand the node for your Postgres system (e.g., PostgreSQL 18).
* Expand the node for your database (default: byzz).
* Expand the Login/Group Roles node.
* Right-click on the user byzz and select Properties.
* Switch to the Definition tab.
* Enter a new password.
* Click Save to apply the new password and close the dialog box.

### Applying the new password in the Server Configurator
* Start the byzz Server Configurator.
* Switch to the Databases tab.
* For all database connections that use the user byzz:\
  Switch to edit mode using the pencil icon and enter the new password in the connection settings for the user database.
* Restart the service.