# Table of contents

1. [Overview](#overview)
1. [Procedure](#procedure)
1. [Information for IT administrators](#information-for-it-administrators)

# Overview

The installation process is roughly divided into the following steps:
* Preparation (language selection, installation type, download and installation of required program prerequisites)
* Installation settings
* Installation of the software

The transition between the individual steps is seamless.

# Procedure

1. Unzip the .zip file (e.g., `byzz11.1.0.zip`) into any folder and run the `byzz.setup.exe` file contained therein.
1. The setup starts with a language selection dialog. Select the desired language by clicking on the corresponding flag.
1. In the following dialog, click on the corresponding button and choose between the two basic installation types:
   * **Client + Server** (also for single-user installations)  
   The program, database, and server service are installed on the target system.
   * **Client**  
   Only the program is installed on the target system.
1. The setup then determines the required program prerequisites, downloads them automatically from the Internet, and installs them.
1. After the program prerequisites have been successfully installed, the welcome dialog box appears.
1. In the next dialog box, you must accept the license terms to continue.
1. Then specify the installation directory (we recommend accepting the default). For the client + server installation type, you must also specify the directory for the data (images, documents, etc.).
1. **[Only for client + server]** If no valid Postgres installation exists yet, the database path (where the Postgres database manages its data) is specified in the next dialog box (we recommend accepting the default setting here as well) and the database installation is started.
1. **[Only for client + server]** Once the database installation has been successfully completed, a selection dialog box will appear in which you can select the appropriate database.
1. **[Only for client + server]** In the next dialog box, the setup program will indicate that no byzz database has been found yet (the traffic light is red) and that one will be created. Simply click on Continue.
1. If you have special devices from orangendental, you can specify in the following dialog whether the necessary drivers or software components should be installed for them.
1. The following dialog shows a summary of the settings you have made. Click Install to start the installation.
1. A progress bar is displayed during the installation.
1. After the installation, the database is set up and this is displayed. The final dialog box shows whether the installation was successful or not. In the case of a client installation, you can still choose whether to start byzz (default) or not. In the case of a client + server installation, the Server Configurator is always started.

# Information for IT administrators

We generally distinguish between two types of networks:
* Domain networks.
* Networks with workgroups.

## Notes for domain networks

* Never use mapped drives from Windows for the data directory! In many cases, this leads to problems with permissions.
* If the data directory is outsourced to a NAS, for example, the domain administrator must create a share for this directory for which all client computers and the server have read and write permissions.
* During installation, the appropriate rules are added to the Windows firewall. These must not be changed or deleted.

## Notes for networks with workgroups

The byzz server service must be run in the context of a user who has access permissions for the data directory. It is best to create a separate user for byzz who has the appropriate rights on all required computers.