# Externe Steuerung von byzz

Entwickler können byzz über die Ausführungsschnittstelle des Server Service steuern. Hierzu stehen Kommandos zur Verfügung, die mit verschiedenen Parametern übergeben werden können.

# Request

`POST` `http://<host>:<port>/v1/exec`

Body Schema (application/json):
```json
{
  "CmdType": "<basic command to execute>",
  "Guid": "518207E8-E8DF-4C16-B43B-F5EE12D2BB34",
  "Text": "<optional description or recognized text>",
  "CmdDesc": "<json>"
}
```

* **CmdType** is the basic command which can be executed. The values are:
  * [CloseOpenEntities](#closeopenentities)
  * [ExecuteCommand](#executecommand)
  * [ExecutePaCommand](#executepacommand)
  * [OpenEntity](#openentity)
  * [OpenPatient](#openpatient)
  * [ToggleFullscreen](#togglefullscreen)
  * [Cancel](#cancel)
  * [Negative](#negative)
  * [Positive](#positive)
* **Guid** is the GUID of a specific client machine on which the result should be executed/visible (if this parameter is omitted the result is sent to all clients).
* **Text** is an optional description or, if the api is called by voice recognition, should be the recognized text. This text will be included in an error discription if the command could not be executed or any other error occurs.
* **CmdDesc** is an (optional) parameter and is mostly a JSON string or another parameter depending on the basic command

# Response

Response schema (application/json):
```json
{
   "CmdType": "<the command from the request object>",
   "Text": "<the text from the request object>",
   "ErrorType": "Default",
   "Message": "<messsage>",
   "PatientError": "<specific patient error" // exists only if the OpenPatient command was used
}
```
* **CmdType** is the given command from the request object.
* **Text** is the given text from the request object.
* **ErrorType** is one of the following values:
  * **None**:  the command was successfully executed
  * **UnknownCmdType**: the command could not be recognized
  * **CmdDescError**: the command is correct but the description was erroneous
  * **Specific**: only set, when the OpenPatient command was used
* **Message** is an additional message (currently not used).
* **PatientError** exists only if **ErrorType** is set to **Specific** and is one of the following values:
  * **NoneFound**: no patients with the specified parameters were found.
  * **MultipleFound**: several patients with the specified parameters were found.

If ErrorType is None, the return code is **200** (OK), otherwise it's **422** (Unprocessable entity object result).

# Commands

## CloseOpenEntities

Closes all open image windows.

CmdDesc is not used in this case.

## ExecuteCommand

Executes a programm command.

### CmdDesc

```json
{
   "Command": "<programm command to execute>",
}
```

### Programm commands

* ClosePatient - Closes the current patient
* OpenPatient - Shows the patient list
* ShowPatientData - Shows the data of the current patient
* Login - Shows the login
* Logout - Logs off the current user
* QuitProgram - Closes the program
* Import - Opens the import dialog
* ImportLive - Opens the Live-Import dialog
* Export - Opens the export dialog
* Print - Opens the printing dialog
* MainMenuBar - Toggles the menu bar visibility
* Toolbar - Toggles the tool bar visibility
* NavigationBar - Toggles the navigation bar visibility
* ReloadView - Reloads the current view
* ControlCenter - shows the control center
* ModelData - shows the model data view
* Xray - shows the xray view
* Ceph - shows the CEPH view
* Opg - shows the OPG view
* Cbct - shows the CBCT view
* Video - shows the camera view
* Documents - shows the documents view
* History - shows the history view
* Search - shows the search view
* Paon - shows the pa-on view
* SecondWindow - Opens the second window dialog
* Catalog - Opens the Catalog
* Xrcb - Opens the xray control book dialog
* SortAscending - Sorts images of the current view ascending
* SortDescending - Sorts images of the current view descending
* ImageSidebar - Shows the sidebar
* ParClassification - Opens the Staging/Grading dialog
* PatientStatistics - Opens the patienten statistics dialog

## ExecutePaCommand

Executes as specific program command in the pa-on view.

<todo>

### CmdDesc:

```json
{
   "Command": "<pa-on command to execute>",
   "ToothSchema": "Fdi",
   "Tooth": "18",
   "MaterialName": "Ceramik",
   "CariesIndex": 2 // 0 - 4
}
```
Command is mandatory all other specifications are optional or only required for specific commands.

* ToothSchema is one of the follwing:
  * Danish
  * En
  * Fdi (default)
  * Fr
  * Usa
* Tooth is the name of the tooth in the specified tooth schema.
* MaterialName is the localized material name as seen in the software.
* CariesIndex is the stage of caries set at the selected teeth.

### PA commands

#### Page selection

Only Command is required.

* SelectPage01
* SelectPagePa
* SelectPagePlaque
* SelectPagePsi
* SelectPageApi
* SelectPagePbi
* SelectPageSbi
* SelectPageTrend
* SelectPageRisk
* SelectPageConfig

#### Tooth selection

SelectTooth requires a specified Tooth. All other commands do not require any further specifications.

* SelectTooth
* SelectPrevTooth
* SelectNextTooth
* SelectUj
* SelectLj
* SelectQ1
* SelectQ2
* SelectQ3
* SelectQ4

#### Caries selection

Selects only the corresponding caries button.

* SelectCariesStage1
* SelectCariesStage2
* SelectCariesStage3
* SelectCariesStage4
* SelectCariesStage5

#### Crown/Filling material selection

Selects only the corresponding material button (MaterialName is required).

* SelectCrownMaterial
* SelectFillingMaterial

#### Set selected caries selection on selected teeth

If ToothName is not set, the last selected tooth is used.

If CariesIndex is not set, the last selected index is used.

* SetCariesV
* SetCariesM
* SetCariesO
* SetCariesD
* SetCariesL

#### Set selected filling selection on selected teeth

If ToothName is not set, the last selected tooth is used.

If MaterialName is not set, the last selected name is used.

* SetFillingV
* SetFillingM
* SetFillingO
* SetFillingD
* SetFillingL

#### Set tooth finding on selected teeth

* SetAttachment
* SetClamp
* SetSplinting
* SetBar
* SetSplint
* SetBracket
* SetBand

* SetPlus
* SetMinus
* SetUnclear
* SetPercussionPlus
* SetFracture
* SetAbrasion
* SetWedgeDefect
* SetBreakthrough

* SetHighLow
* SetTipping
* SetRotation
* SetMovement
* SetRelocated
* SetContact
* SetFissureSealing
* SetMilktooth

* SetToothNormal,
* SetToothGapClosure,
* SetToothMissing,
* SetToothExtraction,
* SetToothCrown,
* SetToothTelescopeCrown,
* SetToothBridge,
* SetToothProsthesis,
* SetToothImplant,

#### Set root finding on selected teeth

* SetRootFilling,
* SetRootFillingInsufficient,
* SetRootFillingTemporal,
* SetRootPin,
* SetRootCap,
* SetRootResection,
* SetRootHemisection,
* SetRootCanalInfection
* SetRootCyst,
* SetRootApicalChange,
* SetRootFracture,
* SetRootRemnant,

Reset any finding on selected teeth

* ResetTooth

## OpenEntity

Opens the newest (default) or the oldest image of a view.

If CmdDesc is empty the last recorded image is opened:
* If a patient is open then it is the last image of this patient.
* If no patient is opened then it is the last recorded image of the current practice.

### CmdDesc:

```json
{
   "ImageType": "<ImageType>",
   "Oldest": "false" // if omitted it's false
}
```

ImageType is one of the following values:

* Cbct
* Ceph
* Document
* Model
* Opg
* Xray
* Video

## OpenPatient

Opens the patient if it is identifiable by the conveyed parameters.

### CmdDesc:

```json
{
  "Number": "<Number>",
  "LastName": "<LastName>",
  "FirstName": "<FirstName>",
  "Birthplace": "<Birthplace>",
  "BirthYear": 1980,
  "BirthMonth": 11,
  "BirthDay": 31
}
```

* If CmdDesc is empty, the **last patient** of the current practice is opened.
* If the patient number is specified, all other parameters are ignored and can be omitted.
* If the patient number is not specified, at least one of the other parameters must be specified.

If exactly one patient is found, it will be opened, otherwise the above mentioned **PatientError** will be set accordingly.

## ToggleFullscreen

Switches between fullscreen- and windowed-mode.

## Cancel

Selects the cancel (Cancel or X) option of an open dialog.

## Negative

Selects the negative (No) option of an open dialog.

## Positive

Selects the positive (OK or Yes) option of an open dialog.

---

[Back to top](#externe-steuerung-von-byzz)
