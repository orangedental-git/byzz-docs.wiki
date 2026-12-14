# General notes
Not all of the versions listed here have been released. In addition to the major versions, numerous intermediate versions have been created, which have also increased the version number.

# Special notes for upgrades
## from 10.2.89 or older to a newer version:
* Please note that maintenance tasks from `byzz Maintenance` will no longer work after an update! Therefore you have to create them again via the configurator.

## from 10.x.x to 11.x.x:
Special changes have been made to some points:
* The storage type of the default login has been revised - you must therefore set it again.
* The method for saving the positions of the image windows has been revised - you must therefore set it again.
* The storage type of the list of recent patients has been revised - the quick selection will therefore be empty.
* The search has been fundamentally revised - all search nodes have therefore been removed.

<!-- ignoreareastart -->
# Major versions
1. [11.1.11](#11111---october-2026)
1. [11.1.5](#1115---august-2026)
1. [10.2.157](#102157---january-2026)
1. [10.2.153](#102153---april-2025)
1. [10.2.149](#102149---july-2024)
1. [10.2.146](#102146---october-2023)
1. [10.2.142](#102142---march-2023)
1. [10.2.121](#102121---march-2021)
1. [10.2.118](#102118---december-2020)
1. [10.2.89](#10289---january-2019)
1. [10.2.65](#10265---june-2017)
1. [10.2.41](#10241---december-2016)
<!-- ignoreareaend -->

# 11.1.17 – December 2026
* The Multi Merger has been added, allowing you to merge multiple databases into a single target database.
* Additional minor bugs have been fixed.

# 11.1.16 – December 2026
* Fixed a bug that occurred only when more than 8 servers were found on a network.
* Fixed a bug that caused the user interface to use too much memory when a background image was used.
* Fixed a bug that caused the app to reload resources from the Internet instead of from the server in certain cases.
* Fixed a bug that prevented companion files from being exported for OBJ models.
* Fixed a bug that prevented Twain scans from being performed correctly in byzz Constancy.
* The Control Center can now be refreshed again by pressing the F5 key.
* Other minor bugs have been fixed.

Translated with DeepL.com (free version)

# 11.1.15 - November 2026
* Fixed a bug that caused the internal viewer to use too much memory when loading a DVT.
* Additional memory and performance optimizations were made.
* In rare cases, antivirus scanners might have incorrectly flagged the installer as suspicious. Adjustments were made to mitigate this issue.
* Other minor bugs were fixed.

# 11.1.14 - November 2026
* Fixed a bug that, in certain cases, could cause video playback to result in a memory leak.
* Fixed a bug that, in certain cases, prevented byzz from contacting the recording service.
* Fixed a bug that caused anonymized DVTs to be exported incorrectly.
* Missing DLLs required for using Sirona sensors have been added.
* Numerous memory and performance optimizations have been implemented.
* Other minor bugs have been fixed.

# 11.1.13 - November 2026
* A bug has been fixed that prevented EzSensors from loading correctly.
* Segmentation operations could cause an error if background tasks were still running - this has been fixed.
* Data from Sidexis 4 can now be imported.
* Minor bugs related to conversions from third-party databases have been fixed.
* Other minor bugs have been fixed.

# 11.1.12 - November 2026
* Optimizations have been made to segmentation processes.
* The EzSensor connection no longer requires manual intervention.
* The recording service now terminates correctly in the event of an error.
* Conversions from denvis to byzz can now be performed.
* A login issue with VDDS calls without a `Doctor` entry has been fixed.
* CBCT Viewer
  * Performance has been significantly improved.
  * Brightness and contrast can now be adjusted in MPR views. This feature is enabled by default and can be accessed by right-clicking. On tablets, the feature must be enabled via the toolbar and can be accessed with a swipe gesture.
  * Measurements can now be taken in MPR views.
  * Measurements in MPR views can be edited in a freely movable window.
  * The “Reset” button now opens a menu and offers options to limit the reset to specific actions (measurements are not affected by this):
    * All – resets everything.
    * As on Open - restores everything to its original state upon loading.
    * Guides and Layers - resets only guides (rotation and translation) and layers in all views.
    * Contrast/Brightness - resets only contrast and brightness.
    * Zoom/Translation - resets only the zoom and translation settings for all views.
  * Additionally, each MPR view has its own Reset button below its name, which resets only the zoom and translation settings for that specific view.
* The following changes have been made to the app:
  * Starting with version 2.0.0, the app is also available for smartphones (not yet available in app stores).
  * Elements in the main view - such as model data, CBCTs, videos, and PDFs - that require a separate view can now be viewed immediately via the full-screen view without any intermediate steps by tapping the eye icon (or the play icon for videos) in the upper-left corner of the preview image.
  * The information icon for the currently selected preview image has been redesigned and is now highlighted in yellow-orange as long as the information bar is visible.
  * The settings have been redesigned and divided into expandable and collapsible sections. When you first open the settings, the “General” section is expanded. Changes to the visibility of the sections made by the user are saved and restored the next time you open the settings.
  * Settings made in the CBCT Viewer within the desktop app are also restored in the mobile app.
  * Images can now be edited by tapping the pencil icon in the upper-right corner of the image view to activate edit mode. This removes all elements from the view and displays a toolbar at the bottom of the screen.
    * In the toolbar, you can use `... ` in the pop-up menu that appears, and you can view a description of the editing functions by selecting “More Information.”
    * Use the “Back” button to undo the last editing action. Using the arrow to the right of it and the editing history list that appears, you can undo all steps at once or just a specific number of them.

  Notes:
  * Edits already made in the desktop app are currently NOT taken into account and cannot be removed in the app.
  * Edits made in the app are currently NOT saved.
* Other minor bugs have been fixed.

# 11.1.11 - October 2026
* Fixed a bug that could cause an error when determining memory usage upon launching byzz.
* Fixed a bug that prevented backups from older Postgres versions from being restored.
* Conversions from VistaSoft and denvis have been prepared.
* Other minor bugs have been fixed.

# 11.1.10 - October 2026
* Fixed a bug that caused the server service to lose its login credentials during the setup update.
* Fixed a bug that could cause an error message to appear with certain TWAIN settings.
* The items in the `Edit Toolbar` dialog can now be moved using drag-and-drop.
* Other minor bugs have been fixed.

# 11.1.9 - September 2026
* Fixed a bug that could cause the server service to crash after migrating or updating from a very old version of 10.
* Other minor bugs have been fixed.

# 11.1.8 - September 2026
* A missing sensor DLL has been added.
* A bug has been fixed that caused the VDDS handoff with target view to result in an error message.
* Several optimizations and bug fixes have been made in the MSSQL Server area.
* Other minor bugs have been fixed.

# 11.1.7 - September 2026
* Fixed a bug that prevented the acceptance process for Green X 21 from completing correctly.
* Fixed a bug that prevented the recording service from starting.
* Fixed a bug that prevented the migrator from starting.
* Other minor bugs have been fixed.

# 11.1.6 - September 2026
* Fixed a bug that could cause the automatic update to time out on the client side during slow network or VPN connections, resulting in the setup being aborted.
* Fixed a bug that could cause the recording window to move to the background during a Twain recording.
* Fixed a bug that could cause the software to crash when attempting to open an external 3D viewer on a computer outside the domain.
* A bug has been fixed that caused an error message to appear and the measurement to be deleted when replacing a measurement with an implant.
* Several optimizations and bug fixes have been made in the MSSQL Server section.
* A bug has been fixed that caused lesion overlays to be incorrectly positioned in transformed (rotated, mirrored) images.
* A bug was fixed in byzz Constancy that prevented recording values from being displayed in the acceptance log.
* A bug was fixed that caused the setup language to be ignored after initial installation, resulting in the system language always being used.
* A bug has been fixed that caused the software to crash due to an access error during VDDS transmission with certain PVS programs.
* A bug has been fixed that prevented patching operations from running.
* Other minor bugs have been fixed.

# 11.1.5 - August 2026
`Change of client-server communication` `Change of the search process` `Merge Databases` `CBCT Viewer`
* A fundamental revision of the communication between clients and server has been made. This is now done via http.
* `Server Configurator`
  + Licensing can now also be done here.
  + Clients are now displayed correctly even if their main window is not visible.
  + Patch operations are now done via the "Update" tab.
  + New databases can now be created in the database settings.
  + The specification and display of remote servers has been revised.
  + A new tab 'Tools' has been added which can be used to perform certain database actions. The description of the individual tools can be found there.
* Image view
  + Icons can now be displayed smaller via the system menu.
  + A new tool has been added: `EzOrtho`.
  + A new tool has been added: Export. This allows the displayed image to be exported immediately.
  + A new tool has been added: Line. This allows a simple line to be drawn. Furthermore, this can be aligned in 90° steps during creation by holding the Shift key.
  + A new tool has been added: Print to PDF. This selects the default PDF printer in the printer settings.
* CBCT Viewer
  + A new, configurable view for displaying CBCTs has been added.
  + New installations use this viewer as the default viewer.
  + Individual CBCT files can now also be exported using this viewer.
* X-ray control book
  + The list can now also be sorted by the practitioner.
  + The "Description" field can now be displayed optionally.
  + A double click can now be used to open the selected image.
  + Test patients (if explicitly marked as such) can now be hidden.
  + Deleted elements can be shown if desired.
* Recording orders
  + It is now possible to specify from when the order is valid.
  + It can now be specified that other workstations are also informed.
* Import
  + Multiple directories with CBCT series can now be imported via drag & drop.
  + It is now possible to import from zip files. Nested files (zip files in zip files) and contained subdirectories are not taken into account. If the zip file is provided with a password, this can be entered accordingly.
* Export
  + New export settings for file names have been provided.
    * The format of the creation date can now be selected.
    * The format of the date of birth can now be selected.
    * The specification `OPT` can now be selected alternatively for OPGs.
  + Up to now, the currently loaded patient was always selected for the email dispatch, provided that an email address was stored for this patient. Instead of only this defined possibility, further options have been added. The following can now be selected:
    * Currently loaded patient (corresponds to the previous behavior, but is now also selected if no email address is available)
    * Last selected partner
    * No preselection
  + You can now specify/change the target person's email for sending emails. In this case, you will be asked whether this should be saved.
  + Anonymization has been expanded in the export dialog. Previously, only patient data was anonymized upon request. A drop-down menu now allows you to choose between the following three options:
    * \- (none)
    * Patient data (practice and practitioner information are retained)
    * Complete (practice and practitioner information are also removed)
  + In the Export dialog, the Export directories setting has been extended to include.
    * First and last name of the patient.
    * Last and first name of the patient.
    * no subdirectory - no subdirectory is created for single files. Elements with multiple files (like model data, CBCTs) are still exported to subdirectories.
  + In the export dialog, entries are now highlighted in color if image options cannot be applied to them.
* Settings
  + General:
    * Under "When opening the patient", you can now specify which screen views should be visible. This can be used to hide buttons on the sidebar, toolbar and menu that are not required.
    * Under "Other" you can now specify that the patient list should be hidden after (1 - 60) minutes.
  + Zoom settings have been removed. The highlight tool setting is now located on the tool when it is visible in the toolbar.
  + Arrangement settings have been removed. These are now located in the status bar of the main window.
  + pa-on: Instead of the standard view (PA findings), you can specify here that the 01 view should always be displayed when transferring findings.
* The following views and dialogs have been revised
  + Documents
  + Series
  + Search
  + History
  + Model data
    * The background of the window has been changed to white.
    * The frame of the window has been removed.
    * The model lighting has been adjusted.
  + Patient list
  + Patient data
  + Login
  + LiveVideo
    * The background of the window has been changed to black.
    * The frame of the window has been removed.
    * Control indicators are now only visible when the mouse pointer is moved to the top or bottom edge of the window.
    * Double-clicking on the video switches between full screen and window view.
    * The size of the preview images can be adjusted with a slider.
  + Catalog
    * The background display for videos has been changed to black.
    * Videos now play automatically.
* Further interface adjustments
  + The display of the last patients in the toolbar has been optimized.
  + Frames have been removed in many places.
  + The icons in the toolbar of the main window have been slightly reduced in size.
  + Patient list
    * Constant and test patients can now be displayed separately (via the 3 dots on the right side of the search bar). Administrators also have more options regarding deleted patients.
    * The list can now be exported in .csv format instead of .txt.
  + Views can now be switched between list and grid view via icons at the bottom of the screen in addition to the usual free view.
* Further import options
  + Documents can now also be imported in the document view via the menu.
  + The image can now also be inserted in the patient data using drag & drop.
* Further export options
  + Patients can now be exported as .zip files.
  + The patient statistics can now be exported in .csv format.
* Migration
  + The duration of the migration could differ between the log output and the result display - this has been fixed.
  + After successful migration, the .mdb file is renamed.
  + The migration log is now output as a PDF file.
* New programs
  + `byzz Merge Migrator`
    * The Merge Migrator has been added and allows databases to be merged into a target database.
    * In addition, the DICOMDIR and PACS migration options from the byzz Migrator have been moved here.
  + `byzz Database System Migrator`
    * The Database System Migrator has been added and allows you to transfer Postgres databases from an older version to a new version.
* The following languages have been added:
  + Danish
  + Italian
  + Portuguese
  + Russian
  + Spanish
* `byzz Constancy`
  + Some graphical and functional adjustments have been made.
  + Operating instructions have been added and can be accessed via Menu -> Help.
  + Several minor bugs and imperfections have been fixed.
* External programs
  + The position of the global switches can now be determined (before or after the object switches).
  + The deletion of an entry must now be confirmed.
* `dentaleyepad`
  + The [dentaleyepad](http://www.dentaleyepad.de/en) from doctorseyes now communicates directly with the server service and no longer requires any additional software.
  + Images that are not assigned to any patient can now be uploaded. The directory for this is located under “\<byzznxtData\>\Upload” by default. dentaleyepad and other sources can thus be used as additional image sources and byzz as the recipient software. To enable the import of these unassigned images, the import function has been made available for this directory via `Import (Uploads)`.
  + This renders the previous import procedure obsolete, which is why the specialized dentaleyepad import has been removed.
* Keywords can now also be adjusted from the image parameters (Open keywords - button at the bottom of the window).
* The mouse-over tooltip now also contains the resolution for camera images.
* The list of visits in the search view can now be filtered.
* A bug has been fixed where deleted users could still be used as the default login.
* Global history: The popup menu that appears when right-clicking on selected images now contains the option to open the associated patient as the first item.
* EzRay parameters are now also read out if the device is connected to another workstation.
* Images can now also be dragged and dropped from the 'Control Center' into your own views.
* OBJ models that do not comply with the standard and contain vertices with color information are now displayed correctly.
* Setup: Server installations can now also be carried out without specifying a database.
* The search has been fundamentally revised. All search parameters are now saved and re-executed each time the view is accessed. Previous search views are removed as their search parameters are not available and the view would therefore be empty.
* Other minor bugs have been fixed.

# 10.2.157 - January 2026
* In the CBCT settings, you can now also specify the port for the segmentation service.
* Other minor bugs have been fixed.

# 10.2.156 - November 2025
*	Fixed a bug that prevented segmentation from starting when there was no network connection.
*	Fixed a bug that prevented certain model data from being saved.

# 10.2.155 - November 2025
*	In the Ez3D-i settings, you can now also specify whether you want to be asked each time whether segmentation should be used.
*	A bug has been fixed that prevented annotations on notes on images from being saved correctly.
*	The “Exclude external images” option for image export is now applied correctly.
*	Several minor bugs in the consistency check have been fixed.
*	Canceling Control Center editing now correctly restores the previous tiles.
*	Other minor bugs have been fixed.

# 10.2.154 - November 2025
*	Segmentation can now be used for Ez3D-i.
*	Other minor bugs have been fixed.

# 10.2.153 - April 2025
* Fixed a bug where opening a CBCT with Ez3D-i multiple times in quick succession could lead to a crash.
* A bug with drag and drop operations when the client is not in a domain has been fixed.
* Fixed a very rare bug that caused patient numbers with spaces to be transferred incorrectly during migration.
* Other minor errors have been fixed.

## Patch - October 2, 2025 ##
* An incorrect version of System.Memory.dll has been replaced.
* VDDS transfer now includes additional information (teeth and comments).
* An error in image transfer has been fixed.
* An updated device file is now included for the PaX-i 3D Green device.
* Images for RIS orders can now be imported.
* UTF-8 is now transferred as the character set for Vatech devices. 
* Other minor bugs have been fixed.

# 10.2.152
* Fixed a bug that caused the program to jump to the login screen instead of exiting.
* Fixed a bug that could corrupt the settings file.
* Fixed a bug that caused many windows to open at the same time.
* External practitioners are no longer listed in the login screen.
* A switch has been added to the practice administration to display external practitioners.
* A bug regarding Ez3Di and screenshots has been fixed.
* An error in the VistaEasy sensor type selection has been fixed.
* Fixed a VDDS error that prevented images from being transferred.
* Fixed a bug that caused X-ray devices with sensor type Demo to be set after migration.
* Fixed a bug where the image comparison option could no longer be deselected.
* Fixed a bug where old server installations were not updated correctly during setup.
* The pa-on XML export now also outputs the PUS values.
* Other minor bugs have been fixed.

# 10.2.151 - January 2025
* A change has been made to the DICOM tags when saving OPG-DICOM files.
* A minor error during VDDS transmission has been fixed.
* Other minor errors have been fixed.

## Patch - February 3, 2025 ##
* Fixed an error when capturing multiframe images.
* Fixed an error that prevented the “Show original and modified image” option from being deselected after activation.
* Fixed a bug during migration related to device types.
* Fixed a bug when deleting images.
* Fixed a bug during VDDS image transfer.
* Fixed a bug that prevented all DICOM tags from being transferred correctly when unpacking multiframe images.

# 10.2.150
* A previously incorrectly set DICOM tag is now written correctly when saving OPG images.
* An error when loading incorrect image annotations has been fixed.
* An error during DICOM printing has been fixed.
* An error when recognizing VSP scanners has been fixed.
* A rare error during VDDS transmission has been fixed.
* A new admin option has been added: Exit when closing the main window. This closes the program completely after closing and does not continue to run as a tray application as before.
* byzz Constancy: An error when importing reference recordings has been fixed.
* byzz Migrator: An error when displaying the results log has been fixed.
* Other minor bugs have been fixed.

# 10.2.149 - July 2024
* Another faulty Vatech VSP scanner file has been replaced.
* Preparations have been made for future versions.
* Fixed an error that caused some image positions to not always be transferred correctly during migration.
* The internal logging for annotations has been slightly extended.

## Patch - September 8, 2024 ##
* Fixed an error in deserialization in images.
* Fixed an error related to DICOM printing.
* Fixed an error related to the display of the migration results log.
* Fixed an error related to the decimal places of DAP values.
* Fixed an error regarding the decimal places of volume heights.
* Fixed an error when reloading a view after VDDS import.
* Fixed an error when saving the last used device in the document view.
* Several minor errors relating to VDDS have been fixed.
* Several minor errors in the Clinic Migrator have been fixed.
* An update has been made regarding the uninstallation of the Vatech VSP scanner.

# 10.2.148
* Images imported via dentaleyepad are no longer marked as external.
* A faulty `Vatech VSP Scanner` file has been replaced.
* Minor bugs in byzz Constancy have been fixed.
* Other minor bugs have been fixed.

# 10.2.147 - February 2024
* Migrator: Migration can now also be carried out via PACS.
* byzz Constancy: Constancy images are now loaded faster.
* VDDS: In the options, you can now specify that the transferred practice number should be ignored (only possible if exactly one practice exists).
* A new device has been added: `x-on vision`.
* Export: When generating file names with custom patterns, the option $P (location or type of image) is now used if an empty text results (e.g. for the case $T, if the title is empty).
* Fixed a problem in the export dialog that caused too much memory to be used for very large images.
* Other minor bugs have been fixed.

# 10.2.146 - October 2023
* Export:
  + The wording of the export option for converting 16 bit images has been adjusted. In previous versions, this option was not saved and had to be set explicitly each time, as this entailed a loss of important image information. This has been changed by popular user request.
  + The export option "Record parameters" could lead to an incorrect display of the exposure time - this has been fixed.
* A rarely occurring error when moving measured values on images has been fixed.
* Fixed an error that could cause entered letters to disappear in the patient list search field.
* Fixed an error that caused the licensing of the "practice" module to be processed incorrectly.
* VDDS:
  + Rotated/mirrored images are now transferred accordingly.
  + For patient transfers where the patient already exists in another practice, a corresponding selection dialog is now displayed.
* Other minor bugs have been fixed.

# 10.2.145 - June 2023
* Minor bug fixes and optimizations were made in byzz Constancy.
* Fixed a crash that occurred when creating thumbnails for extremely small images.
* 16 bit images are now converted back to 8 bit when copying with Ctrl+C, Ctrl+V.
* Fixed a rarely occurring error when querying the data path.
 
# 10.2.144
* Updates of the database during setup and in the `Server Configurator` should now run into timeouts much less often.
* Certain files replaced by patches were not replaced correctly on the next update - this bug has been fixed.
* A new device has been added: `Rayscan`.
* Fixed a bug where X-ray devices were not displayed in the image properties if they were assigned to another workstation.
* DICOM images can now be imported even if they have an incorrect signature.
* Deleted images are now transferred via VDDS as DELETED.
* `byzz Constancy`: All images and documents relevant for an exam can now be exported with one click.
* Other minor bugs have been fixed.

# 10.2.143
* Fixed a bug where the email client was not opened when exporting via email.
* Fixed a bug where additional recordings were not counted when using PayPerUse.
* Fixed a connection error with DICC sensors.
* EzSensor selection when more than one is connected now works correctly.
* EzRay values are now read out via the serial interface.
* Optimizations have been made for `byzz Constancy` regarding the radiator description.
* Predefined placeholders have been added to the global switches of external programs:
  + [LN] Last name of patient
  + [FN] First name of the patient
  + [DOB] Date of birth of the patient
  + [NO] Number of the patient
  + [SEX] Sex of the patient
* Other minor bugs have been fixed.

# 10.2.142 - March 2023
* As part of normative changes to `01/01/2023`, changes have been made to the storage and processing of the can area product.
* The `Vatech VSP Scanner` installation was integrated into the setup.
* If multiple databases were specified in the server settings, only the first database was updated during the setup - this error has been fixed.
* Other minor bugs were fixed.

# 10.2.141
* More adjustments and optimizations were made in `byzz Constancy'.
* Fixed a crash that could occur in certain cases when trying to open the external programs management but there was only an empty list in the settings.

# 10.2.140
* Fixed a crash that occurred when a new bone removal measurement was immediately deleted or the corresponding dialog was cancelled.
* Technician users are now created in the database after a migration.
* Other minor bugs have been fixed.

# 10.2.139
* Added CBCT acceptance testing to `byzz Constancy`.
* Fixed a bug where the included Postgres setup was not recognized on 32 bit systems.
* Other minor bugs were fixed.

# 10.2.138
* The `VSP slide scanner` from Vatech was added.
* Other minor bugs were fixed.

# 10.2.137
* The view of EzOrtho settings was revised.
* Fixed a crash that occurred when the server selection dialog appeared in networks with multiple byzz servers.
* Fixed a crash that occurred when dragging and dropping an image to the desktop from within series.
* The display of `PLY model data` has been revised.
* Other minor bugs were fixed.

# 10.2.136
* Device settings - Camera:
  + A distinction is now made between long and short presses for key combinations.
  + Key combinations can now be reset.
* Image processing: A new tool has been provided which can be used to measure bone resorption.
* `Periodontitis Classification (Staging/Grading)`: A new dialog has been provided to support periodontitis therapy, which takes into account the bone resorption of all measured teeth.
* Multiframe images from the Pax-i can now be saved.
* The `GDT interface` has been extended so that patients can be transferred to other programs.
* Scans in the document module now work correctly again.
* Other minor bugs have been fixed.

# 10.2.135 - October 2021
* Deleted patients can now be restored by administrators in the patient list on demand (without images).
* Fixed a bug where scanning was not possible in the Documents module.
* Partial acceptances can now be performed in `byzz Constancy'.
* Setup: The command line switch -qu (quiet uninstall) can now be used to uninstall without user interaction.
* Other minor bugs have been fixed.

# 10.2.134
* Deleted patients can now be displayed by administrators in the patient list if desired.
* Other minor bugs were fixed.

# 10.2.133
* `byzz Constancy`:
  + Fixed an error when importing reference images.
  + An error when aborting prerecordings has been fixed.
* Info dialog now shows when a patch has been applied.
* Image View: Notes On/Off now works with all annotations.
* Other minor bugs have been fixed.

# 10.2.132
* Patch functionality now works correctly on single user systems.
* `Server Configurator`c: For multi-practice support, the option "Make this database server available to servers on other networks" has been introduced to allow other server services to access the database on this computer.
* A new image annotation has been implemented, which can be used to display the angle between two straight lines.
* Other minor bugs were fixed.

# 10.2.131
* X-ray acquisition has been heavily reworked and optimized in some places.
* Other minor bugs have been fixed.

# 10.2.130
`Change in patient data storage`
`Licensing change`
* Patient data directories are no longer created by patient numbers, but based on the date at the time of first storage.
* Context sensitive help (F1) has been revised.
* Demo images can now be captured in the teleradiograph view.
* For submenus that offer actions on a target screen (e.g. image comparison), the "Show screen information" option has been added to display the current monitor order.
* For thumbnails, the View - Show Thumbnail menu can now display the creation date and time.
* For known file types, a thumbnail image is now displayed in the document view.
* Import:
  + In the directory tree, it is now possible to navigate using the keyboard.
  + Files from DICOM-DIR can now be imported.
* Export:
  + An option has been added through which it can now be decided whether the export directories are created by treatment date as before or with the date at the time of export.
  + The "Anonymize patient data" metadata option now also disables the "Patient name" and "Birthday" options of the view options, as well as the date of birth of the zip options.
* Image properties:
  + The option to display image parameters is now retained, rather than disabled, when no image displays (such as the Patient List or Settings) are active. In these cases, the image parameters are not displayed, but they become active again as soon as an image view is entered.
  + Justifying indications are now provided as a separate item, independent of keywords.
* Image view:
  + For similar recurring filter applications, all applied filters can now be saved as standard filters via the context menu (cross-view). Already saved standard filters will be overwritten. The application of standard filters can also be performed via an icon in the toolbar.
  + For annotations, the line color and width can now be saved as default settings.
* Data backup:
  + The settings for data backup can now also be made in the `Server Configurator`.
  + Deletion automation has been added in the `Server Configurator`, which performs deletion of backups in the specified locations based on the number and age criteria.
  + Automatic database backups are now stored in the `C:\ProgramData\<program name>\AutoBackups\<connection name>` directory. The number of backups is limited. Backups are deleted if they are older than 7 days, but at least 3 are kept.
* Multi-practice support:
Server services can now be connected together as "remote servers" via the `Server Configurator`. Please refer to the manual for more details.
* Change in licensing:
Licensing is no longer based on specific devices, but on purchased modules. Devices of a module-related category (e.g. OPG) can be de-/activated at will without having to change the license.
* An acceptance test for X-ray devices has been implemented.
* A functionality to apply patches has been implemented.
* Fixed a bug where screenshots could be imported into the CBCT view.
* Fixed a bug where navigation with arrow keys in the patient view did not work as intended.
* Other minor bugs have been fixed.

# 10.2.121 - March 2021
* Fixed an occasional error when loading settings.
* The `DICOMDIR` migration now offers options for mirroring small X-ray and camera images and for entering them into the X-ray control book.

# 10.2.120
* The `Green X` device is now supported.
* Preparations have been made to apply server service login settings to future versions.

# 10.2.119
* Device settings: Camera switches can now emulate keyboard keys.
* The new program `byzz.Clinic.Migrator` to migrate SQL Server data has been added.
* Migrator: Migration can now be performed via `DICOMDIR`.
* A bug in the cross-patient search has been fixed.
* Fixed a bug where some images could not be determined in the history.
* Line widths in images can now be saved as default.
* `ibyzzFTP`: The image export has been optimized.
* External programs: A destination folder can now be specified to which the files are exported before the program is called.
* Other minor bugs have been fixed.

# 10.2.118 - December 2020
* An error in writing the DICOM header of the middle layer of CBCT series was fixed.
* An error while waiting for new images via VDDS was fixed.
* Model and video files now use the file name without extension as title when imported.
* Slida connection now works correctly again.
* The STL export window has been revised.
* Other minor bugs have been fixed.

# 10.2.117
* Series: Moving elements of a series, no longer makes them disappear after reloading the view.
* Changes to the `VDDS_MMI.ini` now respect the coding correctly.
* The `DenOptix` scanner connection now works correctly.
* A minor bug in the Sirona Sivision camera connection has been fixed.
* Other minor bugs have been fixed.

# 10.2.116
* Monthly backups for months that have a day selected that is outside the number of days in the month are now performed correctly.
* Opened images in the series view no longer result in incorrect display after closing.
* Fixed a bug where in certain cases `VDDS_MMI.ini` entries were not written correctly.
* Other minor bugs have been fixed.

# 10.2.115
* After deleting custom views that were on top, the view was not refreshed - this has been fixed.
* The "Second window" function can now be closed from the image view when pressing the corresponding button again.
* Scanning in the Documents module is possible again.
* An error in the VDDS transfer of patients whose numbers in the PVS and byzz nxt are different has been fixed.

# 10.2.114
* Names of X-ray facilities no longer accept invalid characters (this includes: / \ : * ? " < > |).
* Export: The image option "All shifts" works as intended again.
* New physicians added to a practice are now immediately displayed in the Admission Order drop-down menu without restarting the application.
* Searching over patient lists that did not have images created for them yet resulted in long searches - this has been fixed.
* Clients are now terminated correctly when the server service is stopped.
* byzz Setup: Setup now exits correctly when the help window is closed if the help command line switch is specified.
* `byzz Migrator`:
  + Keywords are now correctly migrated again.
  + The practitioner is now correctly adopted as the executing practitioner.
* `byzz Constancy`: X-ray parameters of the initial exposure are now correctly transferred.

# 10.2.113
* `byzz Maintenance` no longer displays an error message when closing.
* X-ray control book print output has been optimized.
* Image exports now also show patient titles if specified.
* `byzz Constancy`:
  + The constancy list can be printed again.
  + Deleting X-ray equipment no longer causes a crash.
* Other minor bugs have been fixed.

# 10.2.112
* Newer MS SQL Services are now correctly recognized.
* An error in the time range search (e.g. in the patient statistics) has been fixed.
* Other minor bugs have been fixed.

# 10.2.111
* Integration of clinic functionalities:
  + Practice administration: In the course of adjustments to use the software system in clinics, the administration was extended accordingly. The original hierarchy `Practice → user` has been replaced by the hierarchy `Practice → Department → User group → User`. For more information, please refer to the manual.
  + Support of PACS/RIS: Appropriate settings can now be made via the `Server Configurator`.
  + When using RIS, the acquisition orders are replaced by RIS orders.
* External image management: In the course of implementing the clinic functionalities, images acquired via third-party software can now be handled and displayed separately. Please refer to the manual for more information.
* When exporting with DICOM option explicitly set, saving as DICOM Dir can now additionally be selected.
* Patient data can now be displayed via `File → Show patient master data'.
* In the login dialog, the user list can be filtered via a search field.
* The number of patients in the quick selection can now be set via `Options → General → Other`.
* The patient list can now be filtered via date ranges so that only patients whose last image was created within the specified time period appear.
* Single selection of images in the image views now also works with Shift key pressed and left-click (previously only with Ctrl).
* The X-ray control book has been revised. The Source, Sensor and Test Block columns have been removed and replaced with the Facility column. Likewise, the Attending Physician and Ordering Physician columns have been removed and replaced with the Performing Physician column. The Justifying Indication column has been added.
* Setup: To simplify client installations with many stations, the setup can now be provided with command line switches (instead of -, / is also possible):
  + -help or -?
Show help.
  + -q[uiet]
Install in the background. Only valid for a client-only or upgrade installation. Ignored if a server installation is performed.
  + -i[nstallpath]
The installation path (default: `C:\Program Files (x86)\byzz nxt`).
* The model data display now no longer causes the program to crash when the program is used via a remote desktop connection.
* TransCrypt: An error when receiving OPG and CBCT data has been fixed.
* Image display: The toolbar display can now be hidden/shown via `View → Toolbars → Image View Toolbar` or the Image View system menu (the icon in the upper left corner). This setting is not view specific and applies to all views.
* Preview images are now stored in a subdirectory within the respective patient directory, just like the image data. This results in a drastic reduction of the database size, so that backups are smaller and created faster.
* The creation and display of preview images of the respective views has been optimized.
* Keyboard shortcuts
  + To be more consistent with the keyboard shortcuts commonly used in Windows environments, the teleradiography `F10` and CBCT `F11` shortcuts have been removed and are now accessible via `Ctrl + F10` and `Ctrl + F11` respectively.
  + The following have also been changed
    * History - was `F8`, now `Ctrl + F8`.
    * Search - was `F9`, now `Ctrl + F9`.
  + Key `F11` is now used similar to most browsers for switching between window and full screen view with title bar removal.
* Other minor bugs have been fixed.

# 10.2.104
* SIUCOM is now correctly supported.
* Faulty .bmp bitmap files no longer cause an error in the program.
* A bug in the SLIDA interface has been fixed.
* An error of the TWAIN interface concerning video recording has been fixed.
* Other minor bugs have been fixed.

# 10.2.103
* The `VDDS_MMI.ini` is updated correctly again.
* Findings transfers with implant and crown are now correctly transferred.
* In the X-ray control book, the patient number can now be displayed and printed on request.

# 10.2.102
* Closing the application while series are being edited no longer causes a crash.
* Checking whether a database can be migrated is now performed before the license check.
* Fixed a bug that caused the burn operation not to work if no other export operation has been performed yet.
* Fixed a bug where sorting the patient list caused a crash if the patient number had more than 18 characters.
* Backup tasks are now executed correctly when the system returns from sleep mode instead of rebooting.

# 10.2.101
* Scheduled backup tasks are now executed correctly even after a server restart.
* Checking whether a database can be migrated now works as intended.
* Output during migration has been optimized.
* Other minor bugs have been fixed.

# 10.2.100
* Minor bugs were fixed during data migration from the old byzz software.
* Notes regarding access to network drives (UNC) have been added to the `Server Configurator`.
* During x-on scan the default values are set correctly.
* The default path to the Ez3D-i is entered correctly.
* Image transfer of X-ray images between X-ray scanner and byzz nxt has been revised.

# 10.2.99
* Fixed a bug that caused the switchable text information to be drawn in the images when printing, as it was when exporting.
* `Gendex VisualiX eHD` sensors are now supported.
* Other minor bugs have been fixed.

# 10.2.98
* Images created via acquisition orders now take over the executing physician of the order instead of the logged in one.
* `byzz Constancy`: If a user of the User group is logged in, constancy recordings are now always assigned a user of the Physician group instead of the logged in user.

# 10.2.97
* `Server Configurator` - Maintenance: Any number of backup directories can now be specified and made available via an alias in `byzz Maintenance`. Backups can thus be stored in different locations again if required.
* `byzz Maintenance`:
  + Backup storage is now defined by specifying a storage location (= an alias for a directory).
  + Backups as well as restores are now also separated by location.
* Other minor bugs have been fixed.

# 10.2.96
* In the login dialog the display of too long names is now limited.
* Open image parameters are now no longer closed on every view change, instead they remain open if the new view is also an image view.
* In full screen mode it could happen that the window was slightly cut off at the edges - this has been fixed.
* `byzz Constancy`: The time units in the main window are now displayed correctly again.
* Other minor bugs have been fixed.

# 10.2.95
* TransCrypt: A bug was fixed where certain model and document data could not be sent or received.
* VDDS
  + Fixed a bug where the `Control Center` view was not updated after a new patient was transferred.
  + Fixed a bug where an image was not displayed.
  + Fixed a bug where an incorrect patient number was displayed.
* Fixed an error that caused the constancy check reminder setting to be offset by one day.
* If there were no elements in the catalog yet, wrong root nodes were displayed - this has been fixed.
* Other minor errors were fixed.

# 10.2.94
* The capture confirmation dialog can now be disabled in the admin settings.
* Opened images can now be copied to the clipboard.
* Fixed a bug that always displayed documents with a size of 1KB if the client was not in the same domain as the server.
* `byzz Constancy`
  + Original recordings can be edited correctly immediately after creation.
  + Fixed an error when copying a recording that caused the interface to be unusable.
  + The print dialog for printing the constancy list has been revised.
  + Aborting the login process no longer causes a crash.
* TransCrypt notifications work as intended again.
* The implant list of the image view is now updated correctly after editing.
* Main view magnifier function now works with unusual monitor constellations and screen scaling.
* Printing:
  + A font size (small, medium, large) can now be selected for the text options.
  + The practice address is now displayed in the header, if it is stored. Otherwise, the address is taken from the license data, if this is also stored.
* If the program was running and accessed via a remote desktop connection or screen configurations (e.g. changing the resolution) were made, an interface error could cause a crash - this has been fixed.
* Other minor bugs were fixed.

# 10.2.93
* Added a button in the upper left corner of the image view to zoom the image to the original position without opening the zoom monitor.
* Document view: Double-clicking on images, videos and models now opens the internal viewer (without zoom function).
* A button for the `Control Center` has been added to the toolbar of the main view.
* X-ray control book:
  + The patient number can now be optionally added.
  + When printing, the current column sorting is now respected.
* CBCT data without corresponding file extension are now correctly imported and corrected.
* In the login dialog, the user group is now additionally displayed behind each name.
* Other minor bugs have been fixed.

# 10.2.92
* Fixed some file access problems for machines located outside domains.
* Documents: Renaming now works correctly again.
* Burning: Fixed an error when creating images in the file system.
* The patient list is now sorted more naturally, so sorting by number in particular gives a better result.
* Fixed an error in the patient mask that in some cases prevented the correct practice or practitioner from being set.
* Update of the setup
  + Installation and update: If available, all database connections are now observed and all accessible databases are updated. Here a validation takes place, which checks online whether a maintenance contract is present or not. If this is not the case or no internet connection is possible, an update code must be entered for each database to be updated (except demo databases). For the Postgres administration database associated with the respective database, the password can now be entered if required.
  + Uninstallation: credentials for the server service are now correctly removed from the system.
* `byzz Constancy`
  + Fixed a bug where discrepancies between admission and admission admission were still assumed to be valid.
  + A subsequent device type change is now possible after entering the password.
* Constancy check reminders for inactive devices are no longer displayed.
* Disabling auto-rotation for scanners now works correctly.
* Notes: The cursor for text input now works correctly.
* Export: If for some reason files cannot be read correctly, already the start of the export process is aborted with a message.
* Print: A button is now offered to print via the system dialog, which allows further settings.
* Metadata: In the settings, any keyword lists can now be used for the Justifying Indication. If no list is set for this, a button is visible that allows loading a supplied template.
* Other minor bugs have been fixed.

# 10.2.91
`Conversion to Client-Server Architecture`
* Changeover of the software architecture
  + byzz nxt servers now operate as a background service with sole access to the database and serve as the central connection point for all clients.
  + byzz nxt clients now only connect to the server service and no longer require knowledge of the database.
  + New installations use PostgreSQL in a current version.
  + New configuration tool: `byzz nxt server configurator`.
    * Server-side administrative tasks such as server address and port, sharing on the network, database administration and backup directory definition are performed here. To start the program elevated rights are required.
  + `byzz Maintenance`
    * By providing the configuration tool, the specification of the backup directory is no longer required.
    * For the restore, all previous backups found are now offered in a list.
* As part of the architecture change, many interface updates and adjustments have been made. On some dialogs (e.g. Export), buttons may therefore be in a different position.
* Window positions and sizes now respect monitor configurations with unconventional resolutions and scaling.
* Recording jobs can now be created and sent to other workstations. More detailed information can be found in the manual.
* Administrators can now create a template in the `Control Center` that can be used by any user.
* On multi-monitor systems, the target monitor can now be specified for the Compare Images, Light Table and Test Image functions.
* The opened patient quick selection now shows the same information when hovering over it as in the patient list.
* `byzz Constancy`: fixed an error where the month was marked as failed when printing the constancy list, even though the images were marked as passed.
* x-on Scan settings: Provided a choice of sensor resolution between 600 and 1200 DPI.
* Changes to logout settings are now applied without restarting.
* Export:
  + Internal processing has been reworked to require significantly less C-disk space.
  + Zip options are now offered for all export types (except TransCrypt). The patient's date of birth can be selected as the password or one of your own can be specified. Own passwords are checked for validity.
  + Each export type now uses its own settings. When changing the export type, the last made options for this type are thus set.
* Fixed a crash that occurred when trying to open documents that are not assigned to any application in the system.
* Fixed a crash that occurred when trying to access files that are no longer allowed to be accessed (e.g. due to changed network settings or accidentally changed access rights of the data directory on the server).
* Other minor bugs were fixed.

# 10.2.90
* The import behavior for dentaleyepad was adjusted, so that also images are imported, which can be assigned to a view, but not to a template.

# 10.2.89 - January 2019
* The test image display within the main window works again.
* If more images are delivered via Dürr Scanner than originally requested, they are no longer discarded but saved with the settings of the last image.
* dentaleyepad is now supported. It can now be selected as a device within a series view and used for live acquisition. Furthermore, an import dialog has been provided that allows importing outside of a series capture.
* Other minor bugs have been fixed.

# 10.2.88
* The new functionality dentflow has been added. This guided workflow allows encrypted online data exchange of model and freecorder survey data between customers and a laboratory.
* X-ray control book:
  + The Location column again displays the designations CBCT, OPG, cephalometric and bitewing.
  + Patient images from another practice are no longer displayed.
* VDDS: Fixed a bug where a warning message appeared every time the practitioner was not transferred as well.
* Height and width of camera images are now displayed in the properties.
* The absolute size of images (but not CBCTs) can now be reset via the system menu (via the icon of the upper left corner) of the opened image window.
* Images from the old byzz can be transferred back to the PVS after migration.
* Searching for documents brought no result despite existing documents - this has been fixed.
* Other minor bugs were fixed.

# 10.2.87
* Two errors with using capital letters in database names were fixed.
* A new device (PaX-i Plus) was added.
* The newly added TransCrypt module provides the possibility of encrypted data exchange. For this operation a registration at www.securesend.de is required. Also, please note that this will also require you to update your byzz nxt license to unlock this functionality.
* Export Burning: After creating an ISO file, no more could be created - this has been fixed.
* Other minor bugs have been fixed.

# 10.2.86
* Remote maintenance: An English version of TeamViewer is now included, which is started with language settings other than German.
* Other minor bugs have been fixed.

# 10.2.85
* VDDS: The date of birth of transferred patients is now checked. If the date is before 01.01.1900 or in the future, a message is issued to correct the data first.
* Constant exposures now no longer appear in the X-ray control book.
* An error when creating .iso files has been fixed.
* Annotations: Optimizations have been made to the display of arrowheads and fonts.
* Fixed several minor bugs related to exposures via the c-on nxt camera.
* Fixed a bug related to exposure time.
* Fixed an error during migration regarding the number of PayPerUse shots.
* Reminder for constancy check:
  + Inactive X-ray equipment is now disregarded.
  + In some cases an incorrect date was displayed - this has been fixed.
* Options:
  + Practice management:
    * Logged in users can now no longer change their user group.
    * Fields are now available for address and contact information entry for practices.
  + General:
    * Added a switch that provides a button in the patient view to create and display a QR code for key patient data.
    * A switch has been added to allow hiding of patient names in the main windows.
  + Buttons of the pa-on view can now be hidden (even if no longer visible, the 01 view currently remains the default view).
* A bug caused additional saving of documents in the database - this has been fixed.
* `byzz Maintenance`: an error when restoring databases whose name contained capital letters has been fixed.
* Search:
  + Searches now always require at least one criterion.
  + If more than 250 images are found, only the first 250 results are displayed.
  + Searches no longer include results from catalogs.
* Other small bugs have been fixed.

# 10.2.83
* Image overlay: in addition to the possibility to reset the transformation by double-clicking (left - position; right - scale), a reset button has been added.
* Fixed a bug that displayed some of the images in wrong size when opening multiple images at the same time.
`byzz Constancy`: fixed a bug when changing brightness and contrast.
* Shooting parameters: After entering a value, the input window of the next parameter opens (this does not apply to the DAP).
* Recording confirmation window: a tooltip now appears when the mouse pointer is over the OK button and it is disabled.
* Fixed a bug that distorted images migrated from the old byzz.
* Other minor bugs have been fixed.

# 10.2.82
* VDDS: Same patients from different practices can now be transferred.
* InfoDots can now be created without a tooth reference.
* Several minor bugs have been fixed.

# 10.2.81
* Documents:
  + An error when moving directories has been fixed.
  + The context menu via the right mouse button is now also displayed in the tile view.
  + Renaming now also works in tile view.
  + For security reasons, creating, renaming, deleting and moving folders can now only be done by an administrator.
  + Document views now support multiple selection. However, no selection frame is currently available and will be provided in one of the next releases. For now, multiple items can be selected or deselected by using the Ctrl key when left-clicking.
  + Options for PDF creation are now available via Device Settings-Documents-Twain, so that PDF documents can already be created when scanning single or multiple images.
  + If only images and PDF documents are involved, all currently selected elements can be combined into one PDF document after entering a name for the PDF file. The order of the pages in this case corresponds to the order of the document selection. The new PDF document will be created under the following aspects:
    * One image corresponds to one page.
    * Page size and orientation correspond to that of the image.
    * PDF documents are inserted according to the selection order.
  + Drag & Drop to external applications now works as intended.
* Export to email: The patient's last name can now be used as password.
* Options-Small X-ray: X-ray parameters for facilities can now be preset.
* Other small bugs have been fixed.

# 10.2.80
`Changes regarding DSGVO`
* Tooth selection with the help of the tooth scheme: Since for a not inconsiderable number of persons the correct use of the tooth selection was not completely clear, it was adapted as follows:
  + Tooth groups (bitewings, quadrants, etc.) continue to stand alone, i.e. these cannot have secondary teeth or act as secondary teeth themselves.
  + Tooth selection by drag and drop (drawing a rectangle) over the teeth has been retained. As before, an attempt is made to determine the main tooth (marked with orange) via the center of the rectangle.
  + A left click on an already marked secondary tooth makes it the main tooth and the previously marked main tooth a secondary tooth.
  + A left-click on an unmarked tooth removes any previous markings and sets the clicked tooth as the main tooth.
  + A right-click on a marked secondary tooth deselects the secondary tooth.
  + A right-click on an unmarked tooth sets the marking as a minor tooth.
* Changes regarding the upcoming `DSGVO`:
  + Since administrators have any rights, from now on users of the user group Administrator cannot be used for the default login. If this is the case, the following applies:
    * Normal start: The default login is reset and the login window appears.
    * Start via VDDS: The user is downgraded to the user group Doctor and the program starts normally. If this is the administrator (which should normally never be the case), the user must be adjusted in the PVS, otherwise the window will appear each time and the login window will be displayed afterwards.
In all cases, a note will also be displayed.
* Settings:
  + Admin: The option "Small X-ray exposures require exposure parameters" has been added. If this is activated, the values voltage, current, exposure time as well as the X-ray setup must be set in the exposure confirmation window after the exposure, otherwise the window cannot be closed (a corresponding hint is displayed when trying to close the window with X).
  + Export: File names can now be customized. A detailed description of the available options can also be found here.
  + General: Log files can now be exported as a zip file using the "Export Log Files" button.
  + Camera - Live Import: The option "Delete unimported images after import process" has been added. If this is activated, all displayed elements of the import window will be deleted after the import process, unless they have been marked for import.
* FrameViewer: If the right mouse button is pressed while using the FrameViewer tool, a selection dialog is displayed offering options to save the entire image including the visible FrameViewer elements, or only the contents of the FrameViewer.
* If byzz nxt was closed during a series edit, a crash occurred - this has been fixed.
* `byzz Maintenance`:
  + Restore now uses the current default connection settings and no longer generally uses the name "byzz" as the database.
  + Two bugs that prevented automatic incremental and full backups have been fixed.
* Printer settings made within byzz nxt now no longer override the current user's Windows printer settings.
* Country selection in the patient screen now displays countries correctly.
* 3D datasets are now opened correctly by Ez3D-i.
* Annotations:
  + Annotations on mirrored OPGs are now correctly displayed in the image preview.
  + Under certain circumstances, scaling of fonts did not work as intended - this has been fixed.
* Patient selection: A rarely occurring error when double-clicking the mouse and pressing the control key at the same time has been fixed.
* If preview images are not selected by drawing a frame but one after the other, the order of the images is now respected when the image comparison is activated.
* Image parameters: The time can now be adjusted as well.
* Model data: If no changes have been made, the preview image is no longer regenerated.
* X-ray control book: The OPG/Ternography option has been separated into two individual options.
* The options for importing and exporting the catalog have been added.
* The preview image information now shows the volume size rather than the image size for CBCT images under FoV.
* The "Relative Density" tool now works correctly on rotated images.
* The context menu of the image processing has been rearranged and now also offers the possibility to save the working position.
* Other small bugs have been fixed.

# 10.2.78
* A new variant for customizing the program look has been implemented. This results in a uniform new design. The ability for user customization will be made available at a later date.
* Automatic rotation for scanners is now turned off by default.
* With the log level "Detailed", VDDS log outputs are now rendered in more detail.
* VDDS: The option "Send only indication tooth via VDDS" has been added.
* Annotations:
  + Measurement values are now updated immediately when the absolute size is changed.
  + Measurement sections are now highlighted when the mouse pointer is over a specific section in the section list.
  + InfoDots now always have the correct color.
  + The "Free Rotation" tool can now be activated again.
  + The "Relative Density" tool can now be enabled again.

# 10.2.77
* Two bugs concerning stopping and canceling recordings with x-on nxt sensors have been fixed.
* `Control Center':
  + Preview images now show annotations.
  + Changes are now immediately displayed after closing the image view.
* Several minor issues related to annotations and fonts have been fixed.
* Images can now also be printed with annotations if desired.
* Fixed a focus problem when closing the image view.
* Fixed a VDDS login issue related to a new handler.

# 10.2.76
* Other minor bugs regarding Morita devices have been fixed.
* In very rare cases where an intermediate version of Postgres was already installed on a server, the Postgres installation was not recognized correctly - this has been fixed.
* `byzz Maintenance`: Backup tasks can now be created again.
* The FrameViewer tool now includes a schematic visualization (progress bar) of the Bukkal lingual position of the currently visible image.
* Fixed an update problem with thumbnails of newly captured images.

# 10.2.75
* LiveVideo thumbnails are displayed correctly in the `Control Center` again.
* Image view and annotations:
  + Fixed a bug related to an empty implant list.
  + Annotations buttons are now disabled when the annotations display is turned off.
  + Images are now no longer moved with the left mouse button held down - the control key must now also be held down.
  + Holding down the left mouse button now activates a lasso function that can be used to select multiple annotations. Annotations selected with this can only be deleted. To activate, each annotation must still be clicked individually.
  + It is now no longer possible to zoom out beyond the maximum image size. Currently, there are still a couple of inconveniences related to window size changes. If the image disappears from the zoom area or other problems occur, the image can be brought back into the visible area via the zoom monitor and the "Home" button there (thick arrow pointing up).
* The FrameViewer function has been revised.
* Device Settings-Camera-Video: Settings are now updated correctly when entering the respective camera view.
* Camera view now remembers which camera was last used.
* Automatic logout is now only initiated when only the main window and no other windows are open.
* PayPerUse: Warning messages were still issued more when Unlimited status was reached - this has been fixed.
* Copy operations (of image data) via Control-C from foreign programs and paste into byzz showed empty preview images - this has been fixed.
* To clarify the process, the hint message when opening patients appears on a colored background.
* Outdated setup files that may have remained in the server-byzzSetup folder no longer result in a state where byzz cannot be started.
* Displaying and saving the path to the VCapture software now works correctly.
* Drag & Drop into the catalog now works correctly again.
* VDDS import can now be started from any view with the patient loaded.
* An error related to Morita devices has been fixed.
* Other minor bugs have been fixed.

# 10.2.74
* Slight performance optimizations were made in the image views and in the `Control Center`.
* Some controls have been revised.
* Images marked with as image type teleradiograph are now taken over correctly during migration.
* Loading of images is now limited to a maximum image size of 32 megapixels for the time being (corresponds to maximum resolutions of e.g. 7000 * 4793 or 6000 * 5592). When trying to import larger images, a corresponding note is displayed.
* Users can now log out (`File → Log out`). Additionally, in the admin settings, the possibility has been added for the program to automatically log out the current user in case of prolonged inactivity (after one to max. 720 minutes).
* An information system has been implemented that makes messages from byzz nxt visible in the status bar (appears as "i" in the status bar). A distinction is made between permanent and deletable messages, whereby the number of deletable messages is limited to 10. Currently there is only a permanent message if there are hidden images in a view. Deletable messages are for example information that images have been copied, moved, deleted or imported. These messages are currently very simple and will be specified at a later date.
* Acceptance protocols for Vatech devices have been added. These can be called from within the program (`Help → Protocols → Acceptance xxx`).
* Starting the scan process from the document view now works correctly again.
* The transfer of licenses at migration start now works correctly again.
* Implant sizes can now be changed with the mouse.
* If external storage is activated during import, it is now checked whether the storage path is set correctly.
* New CBCTs are no longer placed behind existing ones in the view.
* Sorting of the patient list is now saved correctly.
* Burning in byzz nxt 3D caused a crash in some cases when the "Eject after burning" option was enabled - this has been fixed.
* Fixed an error when activating scanning in the document view.
* An option to rotate x-on scan recordings is now provided.
* Font and line sizes of measurements are now scaled correctly.
* `byzz Constancy`: Acquisition parameters are now also displayed for constancy acquisitions.
* All teeth including bitewings (not only the main tooth) are now transferred via VDDS.
* Data paths for new Vatech devices have been updated.

# 10.2.73
* The printing process for patient statistics has been revised.
* The printout of the X-ray control book no longer contains the columns Test block, Attending physician and Ordering physician.
* The display of decimal places in the exposure parameters has been revised.
* MultiFrame images now have the same icon overlay as MultiFile images.
* The x-on Scan drivers have been updated.
* Added the option to perform constancy check to many devices in the device settings.

# 10.2.72
* The printing process for the X-ray control book and patient list has been revised.
* MultiFrame images now start with an image from the center of the image series via FrameViewer.
* Added configurable reminder function for constancy check.
* Other minor bugs have been fixed.

# 10.2.71
* VDDS:
  + A bug in patient handover has been fixed.
  + The crash during image transfer when an image is not available has been fixed.
* The purchase date text in the PayPerUse log has been corrected.

# 10.2.70
* MultiFrame images can now be captured and imported.
* Fixed an error when viewing and editing the notes.

# 10.2.69
* All main views except Small X-ray now allow moving thumbnails beyond the bottom edge.
* Newly imported or captured images are specially marked when inserted into the view, so that they are now easier to identify. This marking is removed with the first selection change on the respective preview image or when switching views.
* MultiFrame images are now supported. At the same time for these and also MultiSlice images the possibility was introduced over the tool "Frame Viewer" in an area which can be shifted with the mouse over the other layers to scroll.
* The new insertion of images in views has been revised.
* A hint is now displayed when documents and model files cannot be found.
* Some bugs in the milk tooth view have been fixed.
* An export error in `byzz Constancy` has been fixed.
* A display error in the VDDS options has been fixed.
* A minor bug in the CBCT options has been fixed.

# 10.2.68
* An error in saving small X-ray images (rotation by 90°) has been fixed.
* Bite wings now display their index in the order of exposures in exposure mode.

# 10.2.67
* `Control Center`
  + "Refresh View" (F5) now updates correctly.
  + Upper and lower jaw placements now appear in the correct tile.
* Fixed a bug in the Trophy implementation.
* Morita has been implemented.
* Export-Send:
  + Fixed a bug in the calculation of the number of files to send.
  + Send to partner now always creates a zip file.
* The patient image capture in the patient mask has been restored. Clicking on the patient image, or its placeholder, starts the recording (prerequisite: a camera has already been entered in the device settings video).
* x-on nxt driver files have been re-signed.
* Printing from the image view now works correctly again.
* Added an option to use image orientation in many device settings.
* Burning processes output status messages correctly again.
* Saved X-ray parameters are now set correctly for multiple exposures.
* Advanced search now searches as "And" search again by default. An option to turn off has been added to the interface.
* The manual has been updated.
* Help has been updated.

# 10.2.66
* Fixed a crash of the advanced search when using the patient criterion.
* Fixed an error related to right-clicking on CBCT images.
* Copying CBCTs to other patients now also copies non-series elements correctly.
* Fixed a data transfer error related to Z1.
* PayPerUse settings are now correctly applied during migration.
* pa-on view:
  + The configuration of the view offers other languages as selection independent of the main program, but a change showed effect only for the languages German, English and English (USA). This has been fixed (the change of language still does not show a message, however, and requires a restart of the program).
  + A display error in various subviews has been fixed.
* Documents can now also be transferred via VDDS.
* The background settings of the history now work correctly.
* The `Control Center` settings now contain an option to (de)activate exact image assignment to corresponding tooth elements.

# 10.2.65 - June 2017
* Immediate login after a new installation into the user created in the new license could lead to a crash - this has been fixed (this bug only affects versions 10.2.62 and newer).
* The absence of the default alignment of the milk tooth 75 has been fixed.
* Fixed a display error in PayPerUse device licensing.
* Applying the "de-speckle" filter no longer causes a crash. However, the functionality is currently still incorrect for certain color images - this will be fixed at a later date.

# 10.2.64
* Fixed an error when migrating images that use the "Despeckle" filter.
* Images of deciduous teeth in quadrants 3 and 4 could cause a crash. This has been fixed.
* Fixed a view error for patients transferred via VDDS.
* The Salutation and Status fields in the patient view work correctly again.

# 10.2.63
* The unit display in the measurement window now works correctly.
* An error when changing the background settings of the views has been fixed.
* Preview images can be moved again immediately after import.

# 10.2.62
* An obsolete core component has been replaced by a current one. Among other things, this also results in some visual changes. Themes functionality has therefore been temporarily removed and will be added again at a later date.
* Preview image sizes now behave consistently within a view and can be adjusted in real time via a slider in the status bar at the bottom of the screen.
* The visibility of the following areas can now be toggled via the view menu and status bar buttons: Menu bar, Toolbar, Navigation pane on the left side.
* Export dialog:
  + Larger video files can now be burned.
  + The burn speed option is now automatically (de)activated depending on whether a medium is in the drive, inserted or removed.
  + The e-mail dispatch now offers the option to send e-mails as .zip files and to provide them with a password. Sending is limited to 10 MB and a maximum of 10 files per email by default. This can be adjusted via the settings in the Export tab.
  + Added another option "Send with Cryptshare".
  + Sending by email as well as with Cryptshare offers the possibility to select a partner, which can be defined via the practice settings (see below).
* Practice settings:
  + Editing practices and users no longer removes the last selection of practices and users.
  + Partners can now also be selected as users (and must also be assigned to practices first, just like any other user). Partners are offered as target partners in the export dialog with selected e-mail dispatch. The e-mail address and password defined in the user settings will be used.
  + Editing of practices and users has been moved to modal dialogs.
* Setup:
  + The appearance of the setup has been revised.
  + Adobe Acrobat Reader can now be installed at the end of the setup process if it is not found on the target system.
  + The byzz uninstall now offers the option to delete all settings at the end. However, this does not affect backup settings made with `byzz Maintenance`.
* Patient mask:
  + The calendar display error has been fixed.
  + A manually entered date of birth can now no longer be further in the past than 01.01.1900 or in the future.
* Image parameters can now only be displayed in certain views.
* `Control Center`
  + The saving of the description of the tiles has been revised. Changes in the logic now do not require resetting the interface.
  + The `Control Center` item has also been introduced in the settings. Here all possible tiles are listed as well as the possibility to create process tiles that monitor a specific process and display its main window. To do this, simply drag and drop an .exe file onto the surface and drop it (the associated program must already be running for this, however!). At the moment only the recreation is offered. A change is not possible, but you can delete created process tiles and create new ones. More options will be added over time.
  + The documents tile now displays elements. If they are displayable images, they are displayed. Documents that cannot be displayed are displayed with a placeholder icon.
* Dental Schema:
  + Bitewing buttons have been added to the display of the scheme for small X-ray images.
  + For video images, additional selection buttons are also provided for quadrants, jaws, and for En face and Smile.
  + Subsequent tooth changes for small X-ray and camera now require the specification of a main tooth (= location designation). This is automatically set when the bite wing, quadrant, jaw, smile and en face buttons are set. Explicit tooth assignments allow any number of teeth and also require the main tooth. This is set by clicking the right mouse button.
* To reduce the memory load, the preview images are gradually reduced in resolution as the number increases in the import dialog.
* The series overview now creates preview images of all existing series views the first time they are activated. Each subsequent activation should respond much faster thereafter.
* The display options for the backgrounds of the respective views have been revised and now work correctly.
* Display on second screen ("duplicate window"):
  + This functionality has been revised and can now display any open image depending on the selection. In addition, the catalog can also be used as a source window.
  + If no image is open, the main view is displayed.
  + If the mouse is moved to the top of the screen on the window, a menu appears offering the following options:
  + Display a list of all possible source windows.
  + Toggle full screen mode.
  + Close window.
  + Opened images can now be provided with another button "Show on second screen" in the toolbar (not set by default - must first be added via the toolbar setting). Clicking the button starts the duplicate window (if it is not already visible) and displays the image.
* Recording parameters are now saved per device type and tooth.
* The exposure confirmation dialog has been revised and now shows not only the image parameters, but a list of all exposures taken. Each exposure must be clicked at least once to confirm the exposure. Otherwise, the window can only be closed with X (corresponds to no change).
* Image comparison:
  + The image comparison is now displayed in an extra window (but does not offer any other new features yet - this will be done at a later time).
  + An additional variant of the comparison has been added. Several images can be selected in the comparison window. If exactly two images are selected, the overlay button in the window menu (appears when the mouse is in the upper area of the window) becomes active. Clicking on this button activates the overlay mode, in which the transparency of the upper image can be continuously adjusted using a slider on the right edge of the screen. Additionally, one image at a time can be selected as active on the left side. The active image can be moved in the overlay area of the window with the left mouse button pressed and zoomed with the mouse wheel. Double-clicking with the left mouse button resets the shift. Double-clicking with the right mouse button resets the zoom. With a click on the compare button in the window menu, you can switch back to the image comparison.
* The look of some dialogs has been adjusted.
* A context sensitive help has been implemented. Depending on which window, input field or area of a view is focused (i.e. clicked with the mouse pointer), the corresponding help entry of the help file appears by pressing F1.
* Unsupported languages are no longer displayed in the settings.
* The patient mask is now updated correctly if no patient was open and another user is logged in.
* Escape no longer closes an image window if it is not in full screen mode. Instead, this function has been adjusted so that windows in full screen or maximized now switch back to window mode.
* Document view:
  + Documents can now also be copied and moved to other patients.
  + Analogous to the `Control Center`, thumbnails are also displayed here in the tile view according to the file type.
  + The tile view now also allows resizing via the slider in the status bar at the bottom of the screen.
* `byzz Maintenance`, `byzz Migrator` and `byzz Constancy` now show a button from which TeamViewer can be launched directly.
* `byzz Constancy`:
  + The printout of the constancy list now contains all values.
  + X-ray equipment that is no longer active can now be hidden.
* The X-ray control book now contains a button to filter for elements with empty entries, i.e. when either the voltage, current or exposure time is 0.
* Image parameters for import now include an element for today's date in the date selection.
* Drag & Drop now works for newer Microsoft Word versions.
* DICOM images without signature are now imported (e.g. Morita images).
* Other small bug fixes.

# 10.2.42
* File names are now named correctly when burning to disc.
* Copying certain 16 bit images with Ctrl+C and Ctrl+V to another view did not work under some circumstances - this has been fixed.
* Screenshots from byzz 3D are now correctly saved in byzz nxt.
* Manual patient creation now only allows a date range from 01/01/1900 to the current date.
* If during server setup a data path was specified on a non-accessible drive or if the current user did not have sufficient rights, the setup aborted with a cryptic error message. This error message has been expanded somewhat and now displays a plain text message in the first line.
* Memory consumption when printing the X-ray control book has been optimized.
* Measurements:
  + Measurements that can become reference measurements no longer accept minus in the input.
  + Measurements now accept dot and comma in the input.
* VDDS:
  + Different practices with the same patient numbers are now handled correctly.
  + VDDS settings:
    * It can now optionally be specified that colored X-ray images are transferred as analysis results.
    * It is now possible to optionally specify that CBCT series are not transferred.
  + Administration settings:
    * It can now optionally be specified that a default login is used when starting via VDDS.

# 10.2.41 - December 2016
`Original Release`
