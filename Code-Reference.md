# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`f8f6502`](https://github.com/Ajimaru/OctoPrint-SpoolManagerExtended/commit/f8f65020bd00bd6d3f91971609242e82efc7677c)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_SpoolManagerExtended.DatabaseManager`](#octoprint_spoolmanagerextendeddatabasemanager) · [`octoprint_SpoolManagerExtended.MqttManager`](#octoprint_spoolmanagerextendedmqttmanager) · [`octoprint_SpoolManagerExtended.PrinterUploadAnalysis`](#octoprint_spoolmanagerextendedprinteruploadanalysis) · [`octoprint_SpoolManagerExtended.U1RfidManager`](#octoprint_spoolmanagerextendedu1rfidmanager) · [`octoprint_SpoolManagerExtended.WrappedLoggingHandler`](#octoprint_spoolmanagerextendedwrappedlogginghandler) · [`octoprint_SpoolManagerExtended`](#octoprint_spoolmanagerextended) · [`octoprint_SpoolManagerExtended.api.SpoolManagerAPI`](#octoprint_spoolmanagerextendedapispoolmanagerapi) · [`octoprint_SpoolManagerExtended.api.Transformer`](#octoprint_spoolmanagerextendedapitransformer) · [`octoprint_SpoolManagerExtended.common.CSVExportImporter`](#octoprint_spoolmanagerextendedcommoncsvexportimporter) · [`octoprint_SpoolManagerExtended.common.ErrorMessages`](#octoprint_spoolmanagerextendedcommonerrormessages) · [`octoprint_SpoolManagerExtended.common.EventBusKeys`](#octoprint_spoolmanagerextendedcommoneventbuskeys) · [`octoprint_SpoolManagerExtended.common.FilamentDatabaseService`](#octoprint_spoolmanagerextendedcommonfilamentdatabaseservice) · [`octoprint_SpoolManagerExtended.common.FilamentTagBinary`](#octoprint_spoolmanagerextendedcommonfilamenttagbinary) · [`octoprint_SpoolManagerExtended.common.FilamentTagConstants`](#octoprint_spoolmanagerextendedcommonfilamenttagconstants) · [`octoprint_SpoolManagerExtended.common.FilamentTagKeys`](#octoprint_spoolmanagerextendedcommonfilamenttagkeys) · [`octoprint_SpoolManagerExtended.common.FilamentTagModel`](#octoprint_spoolmanagerextendedcommonfilamenttagmodel) · [`octoprint_SpoolManagerExtended.common.FilamentTagNdef`](#octoprint_spoolmanagerextendedcommonfilamenttagndef) · [`octoprint_SpoolManagerExtended.common.FilamentTagParsers`](#octoprint_spoolmanagerextendedcommonfilamenttagparsers) · [`octoprint_SpoolManagerExtended.common.FilamentTagReader`](#octoprint_spoolmanagerextendedcommonfilamenttagreader) · [`octoprint_SpoolManagerExtended.common.FilamentTagToSpool`](#octoprint_spoolmanagerextendedcommonfilamenttagtospool) · [`octoprint_SpoolManagerExtended.common.InventoryReport`](#octoprint_spoolmanagerextendedcommoninventoryreport) · [`octoprint_SpoolManagerExtended.common.NoteSanitizer`](#octoprint_spoolmanagerextendedcommonnotesanitizer) · [`octoprint_SpoolManagerExtended.common.OctoScaleFirmware`](#octoprint_spoolmanagerextendedcommonoctoscalefirmware) · [`octoprint_SpoolManagerExtended.common.OctoScaleUrl`](#octoprint_spoolmanagerextendedcommonoctoscaleurl) · [`octoprint_SpoolManagerExtended.common.OctoScaleWeight`](#octoprint_spoolmanagerextendedcommonoctoscaleweight) · [`octoprint_SpoolManagerExtended.common.OpenPrintTag`](#octoprint_spoolmanagerextendedcommonopenprinttag) · [`octoprint_SpoolManagerExtended.common.RfidKeyCollision`](#octoprint_spoolmanagerextendedcommonrfidkeycollision) · [`octoprint_SpoolManagerExtended.common.RfidTeachIn`](#octoprint_spoolmanagerextendedcommonrfidteachin) · [`octoprint_SpoolManagerExtended.common.SettingsKeys`](#octoprint_spoolmanagerextendedcommonsettingskeys) · [`octoprint_SpoolManagerExtended.common.StringUtils`](#octoprint_spoolmanagerextendedcommonstringutils) · [`octoprint_SpoolManagerExtended.common.TagFormats`](#octoprint_spoolmanagerextendedcommontagformats) · [`octoprint_SpoolManagerExtended.common.TigerTagIdService`](#octoprint_spoolmanagerextendedcommontigertagidservice) · [`octoprint_SpoolManagerExtended.common.UnverifiableSpoolId`](#octoprint_spoolmanagerextendedcommonunverifiablespoolid) · [`octoprint_SpoolManagerExtended.models.BaseModel`](#octoprint_spoolmanagerextendedmodelsbasemodel) · [`octoprint_SpoolManagerExtended.models.PluginMetaDataModel`](#octoprint_spoolmanagerextendedmodelspluginmetadatamodel) · [`octoprint_SpoolManagerExtended.models.SpoolModel`](#octoprint_spoolmanagerextendedmodelsspoolmodel) · [`octoprint_SpoolManagerExtended.mqttcore`](#octoprint_spoolmanagerextendedmqttcore) · [`octoprint_SpoolManagerExtended.newodometer`](#octoprint_spoolmanagerextendednewodometer) · [`octoprint_SpoolManagerExtended.test.test_AdminDatabaseOperations`](#octoprint_spoolmanagerextendedtesttest_admindatabaseoperations) · [`octoprint_SpoolManagerExtended.test.test_AllowedToPrintWithoutMetadata`](#octoprint_spoolmanagerextendedtesttest_allowedtoprintwithoutmetadata) · [`octoprint_SpoolManagerExtended.test.test_Bambu3mfAndOffsets`](#octoprint_spoolmanagerextendedtesttest_bambu3mfandoffsets) · [`octoprint_SpoolManagerExtended.test.test_CSVRoundTrip`](#octoprint_spoolmanagerextendedtesttest_csvroundtrip) · [`octoprint_SpoolManagerExtended.test.test_CatalogFilters`](#octoprint_spoolmanagerextendedtesttest_catalogfilters) · [`octoprint_SpoolManagerExtended.test.test_DatabaseConnectionThreads`](#octoprint_spoolmanagerextendedtesttest_databaseconnectionthreads) · [`octoprint_SpoolManagerExtended.test.test_DatabaseManager`](#octoprint_spoolmanagerextendedtesttest_databasemanager) · [`octoprint_SpoolManagerExtended.test.test_DumpImportValidation`](#octoprint_spoolmanagerextendedtesttest_dumpimportvalidation) · [`octoprint_SpoolManagerExtended.test.test_ErrorMessages`](#octoprint_spoolmanagerextendedtesttest_errormessages) · [`octoprint_SpoolManagerExtended.test.test_FilamentDatabaseService`](#octoprint_spoolmanagerextendedtesttest_filamentdatabaseservice) · [`octoprint_SpoolManagerExtended.test.test_FilamentTagParsers`](#octoprint_spoolmanagerextendedtesttest_filamenttagparsers) · [`octoprint_SpoolManagerExtended.test.test_FilamentTagToSpool`](#octoprint_spoolmanagerextendedtesttest_filamenttagtospool) · [`octoprint_SpoolManagerExtended.test.test_FirstStart`](#octoprint_spoolmanagerextendedtesttest_firststart) · [`octoprint_SpoolManagerExtended.test.test_InventoryReport`](#octoprint_spoolmanagerextendedtesttest_inventoryreport) · [`octoprint_SpoolManagerExtended.test.test_JobUsageAcrossPauses`](#octoprint_spoolmanagerextendedtesttest_jobusageacrosspauses) · [`octoprint_SpoolManagerExtended.test.test_LegacyMigration`](#octoprint_spoolmanagerextendedtesttest_legacymigration) · [`octoprint_SpoolManagerExtended.test.test_LoadSpoolsByQueryValidation`](#octoprint_spoolmanagerextendedtesttest_loadspoolsbyqueryvalidation) · [`octoprint_SpoolManagerExtended.test.test_MoonrakerFilamentMetaData`](#octoprint_spoolmanagerextendedtesttest_moonrakerfilamentmetadata) · [`octoprint_SpoolManagerExtended.test.test_MoonrakerPrintUsage`](#octoprint_spoolmanagerextendedtesttest_moonrakerprintusage) · [`octoprint_SpoolManagerExtended.test.test_MqttManager`](#octoprint_spoolmanagerextendedtesttest_mqttmanager) · [`octoprint_SpoolManagerExtended.test.test_NoteSanitizer`](#octoprint_spoolmanagerextendedtesttest_notesanitizer) · [`octoprint_SpoolManagerExtended.test.test_NumericFieldValidation`](#octoprint_spoolmanagerextendedtesttest_numericfieldvalidation) · [`octoprint_SpoolManagerExtended.test.test_OctoScaleFirmware`](#octoprint_spoolmanagerextendedtesttest_octoscalefirmware) · [`octoprint_SpoolManagerExtended.test.test_OctoScaleFirmwareCache`](#octoprint_spoolmanagerextendedtesttest_octoscalefirmwarecache) · [`octoprint_SpoolManagerExtended.test.test_OctoScaleUrl`](#octoprint_spoolmanagerextendedtesttest_octoscaleurl) · [`octoprint_SpoolManagerExtended.test.test_OpenPrintTag`](#octoprint_spoolmanagerextendedtesttest_openprinttag) · [`octoprint_SpoolManagerExtended.test.test_PauseByPrinterState`](#octoprint_spoolmanagerextendedtesttest_pausebyprinterstate) · [`octoprint_SpoolManagerExtended.test.test_PlainGcodeFilamentMetaData`](#octoprint_spoolmanagerextendedtesttest_plaingcodefilamentmetadata) · [`octoprint_SpoolManagerExtended.test.test_PrintUsageEventPayload`](#octoprint_spoolmanagerextendedtesttest_printusageeventpayload) · [`octoprint_SpoolManagerExtended.test.test_PrinterUploadAnalysis`](#octoprint_spoolmanagerextendedtesttest_printeruploadanalysis) · [`octoprint_SpoolManagerExtended.test.test_ProgressPrintUsage`](#octoprint_spoolmanagerextendedtesttest_progressprintusage) · [`octoprint_SpoolManagerExtended.test.test_QRCodeLabels`](#octoprint_spoolmanagerextendedtesttest_qrcodelabels) · [`octoprint_SpoolManagerExtended.test.test_ReadTagMatch`](#octoprint_spoolmanagerextendedtesttest_readtagmatch) · [`octoprint_SpoolManagerExtended.test.test_RequiredWeight`](#octoprint_spoolmanagerextendedtesttest_requiredweight) · [`octoprint_SpoolManagerExtended.test.test_RfidKeyCollision`](#octoprint_spoolmanagerextendedtesttest_rfidkeycollision) · [`octoprint_SpoolManagerExtended.test.test_RfidTagKeySource`](#octoprint_spoolmanagerextendedtesttest_rfidtagkeysource) · [`octoprint_SpoolManagerExtended.test.test_RfidTagUid`](#octoprint_spoolmanagerextendedtesttest_rfidtaguid) · [`octoprint_SpoolManagerExtended.test.test_RfidTeachIn`](#octoprint_spoolmanagerextendedtesttest_rfidteachin) · [`octoprint_SpoolManagerExtended.test.test_SaveSpoolRoundTrip`](#octoprint_spoolmanagerextendedtesttest_savespoolroundtrip) · [`octoprint_SpoolManagerExtended.test.test_SchemeVersionParsing`](#octoprint_spoolmanagerextendedtesttest_schemeversionparsing) · [`octoprint_SpoolManagerExtended.test.test_SdPositionPrintUsage`](#octoprint_spoolmanagerextendedtesttest_sdpositionprintusage) · [`octoprint_SpoolManagerExtended.test.test_SettingsOnlyEndpoints`](#octoprint_spoolmanagerextendedtesttest_settingsonlyendpoints) · [`octoprint_SpoolManagerExtended.test.test_ShortJobEndLog`](#octoprint_spoolmanagerextendedtesttest_shortjobendlog) · [`octoprint_SpoolManagerExtended.test.test_SpoolSelectionEvents`](#octoprint_spoolmanagerextendedtesttest_spoolselectionevents) · [`octoprint_SpoolManagerExtended.test.test_SpoolsOnUnusedTools`](#octoprint_spoolmanagerextendedtesttest_spoolsonunusedtools) · [`octoprint_SpoolManagerExtended.test.test_StringUtilsConversions`](#octoprint_spoolmanagerextendedtesttest_stringutilsconversions) · [`octoprint_SpoolManagerExtended.test.test_TableQueryFilters`](#octoprint_spoolmanagerextendedtesttest_tablequeryfilters) · [`octoprint_SpoolManagerExtended.test.test_TagFormatDates`](#octoprint_spoolmanagerextendedtesttest_tagformatdates) · [`octoprint_SpoolManagerExtended.test.test_TagFormats`](#octoprint_spoolmanagerextendedtesttest_tagformats) · [`octoprint_SpoolManagerExtended.test.test_TigerTagIdService`](#octoprint_spoolmanagerextendedtesttest_tigertagidservice) · [`octoprint_SpoolManagerExtended.test.test_U1RfidManager`](#octoprint_spoolmanagerextendedtesttest_u1rfidmanager) · [`octoprint_SpoolManagerExtended.test.test_UnslicedJobFileResponse`](#octoprint_spoolmanagerextendedtesttest_unslicedjobfileresponse) · [`octoprint_SpoolManagerExtended.test.test_UnverifiableSpoolId`](#octoprint_spoolmanagerextendedtesttest_unverifiablespoolid) · [`octoprint_SpoolManagerExtended.test.test_databaseSchemeChain`](#octoprint_spoolmanagerextendedtesttest_databaseschemechain) · [`octoprint_SpoolManagerExtended.test.test_databaseSchemeV12`](#octoprint_spoolmanagerextendedtesttest_databaseschemev12) · [`octoprint_SpoolManagerExtended.test.test_databaseSchemeV14`](#octoprint_spoolmanagerextendedtesttest_databaseschemev14) · [`octoprint_SpoolManagerExtended.test.test_loadSpoolByCode`](#octoprint_spoolmanagerextendedtesttest_loadspoolbycode) · [`octoprint_SpoolManagerExtended.test.test_loadSpoolByRfidTagKey`](#octoprint_spoolmanagerextendedtesttest_loadspoolbyrfidtagkey) · [`octoprint_SpoolManagerExtended.test.test_mqttcore`](#octoprint_spoolmanagerextendedtesttest_mqttcore)

**JavaScript:** [`octoprint_SpoolManagerExtended/static/js/ComponentFactory.js`](#octoprint_spoolmanagerextendedstaticjscomponentfactoryjs) · [`octoprint_SpoolManagerExtended/static/js/ResetSettingsUtilV3.js`](#octoprint_spoolmanagerextendedstaticjsresetsettingsutilv3js) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager-APIClient.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanager-apiclientjs) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager-AddSpoolWizard.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanager-addspoolwizardjs) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager-DatabaseConnectionProblemDialog.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanager-databaseconnectionproblemdialogjs) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager-EditSpoolDialog.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanager-editspooldialogjs) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager-ImportDialog.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanager-importdialogjs) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager-OctoScale.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanager-octoscalejs) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager-SpoolItem.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanager-spoolitemjs) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager-SpoolSelectionTableComp.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanager-spoolselectiontablecompjs) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager-mqtt.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanager-mqttjs) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanagerjs) · [`octoprint_SpoolManagerExtended/static/js/TableItemHelper.js`](#octoprint_spoolmanagerextendedstaticjstableitemhelperjs) · [`octoprint_SpoolManagerExtended/static/js/common/colorPicker.js`](#octoprint_spoolmanagerextendedstaticjscommoncolorpickerjs) · [`octoprint_SpoolManagerExtended/static/js/common/constants.js`](#octoprint_spoolmanagerextendedstaticjscommonconstantsjs) · [`octoprint_SpoolManagerExtended/static/js/common/dialogs.js`](#octoprint_spoolmanagerextendedstaticjscommondialogsjs) · [`octoprint_SpoolManagerExtended/static/js/common/utils.js`](#octoprint_spoolmanagerextendedstaticjscommonutilsjs)

## Python

### `octoprint_SpoolManagerExtended.DatabaseManager`

#### class `DatabaseManager`

<details>
<summary>Methods (45)</summary>

**`readSchemeVersion(databaseSettings)`**

_No docstring._

_staticmethod_ **`buildDefaultDatabaseFileLocation(pluginDataBaseFolder)`**

_No docstring._

**`initDatabase(databaseSettings, sendMessageToClient)`**

_No docstring._

**`assignNewDatabaseSettings(databaseSettings)`**

_No docstring._

**`getDatabaseSettings()`**

_No docstring._

**`getLocalDatabaseSettings()`**

_No docstring._

**`isActiveDatabase(databaseSettings)`**

_No docstring._

**`testDatabaseConnection(databaseSettings=None)`**

_No docstring._

**`getCurrentErrorMessageDict()`**

_No docstring._

**`connectoToDatabase(withMetaCheck=False, sendErrorPopUp=True)`**

_No docstring._

**`closeDatabase()`**

_No docstring._

**`isConnected()`**

_No docstring._

**`isSchemeUpgradeNeeded()`**

_No docstring._

**`recheckSchemeUpgradeNeeded(withReusedConnection=False)`**

_No docstring._

**`showSQLLogging(enabled)`**

_No docstring._

**`backupDatabaseFile(databaseSettings=None)`**

_No docstring._

**`readLocalDatabaseSnapshot()`**

_No docstring._

**`reCreateDatabase(databaseSettings=None)`**

_No docstring._

**`insertSpools(spoolModels, databaseSettings, onProgress=None)`**

_No docstring._

**`copySpoolData(databaseSettings=None)`**

_No docstring._

**`restoreFromSQLiteFile(uploadedDbPath, mode)`**

_No docstring._

**`exportMySQLDatabaseDump()`**

_No docstring._

**`createLocalDatabaseBackup()`**

_No docstring._

**`upgradeExternalDatabaseScheme(createBackupFile=True, useExternal=None)`**

_No docstring._

**`importMySQLDatabaseDump(dumpText, importMode)`**

_No docstring._

**`loadDatabaseMetaInformations(databaseSettings=None)`**

_No docstring._

**`loadFirstSingleSpool(withReusedConnection=False)`**

_No docstring._

**`loadSpool(databaseId, withReusedConnection=False)`**

_No docstring._

**`loadSpoolByCode(code, withReusedConnection=False)`**

_No docstring._

**`loadSpoolByRfidTagKey(rfidTagKey, withReusedConnection=False)`**

_No docstring._

**`loadOwnWriteSpoolByRfidTagKey(rfidTagKey, withReusedConnection=False)`**

_No docstring._

**`markRfidTagKeySource(databaseId, rfidTagKey, rfidTagKeySource, withReusedConnection=False)`**

_No docstring._

**`countSpoolsByRfidTagKey(rfidTagKey, withReusedConnection=False)`**

_No docstring._

**`loadSpoolTemplates(withReusedConnection=False)`**

_No docstring._

**`getMaxSpoolDatabaseId(withReusedConnection=False)`**

_No docstring._

**`loadAllSpoolsByQuery(tableQuery=None, withReusedConnection=False, databaseSettings=None)`**

_No docstring._

**`saveSpool(spoolModel, withReusedConnection=False, suppressConflictMessage=False)`**

_No docstring._

**`getLastSaveOutcome()`**

_No docstring._

**`countSpoolsByQuery(tableQuery=None, withReusedConnection=False)`**

_No docstring._

**`countAllSpools(withReusedConnection=False)`**

_No docstring._

**`loadCatalogVendors(withReusedConnection=False)`**

_No docstring._

**`loadCatalogMaterials(withReusedConnection=False)`**

_No docstring._

**`loadCatalogLabels(tableQuery, withReusedConnection=False)`**

_No docstring._

**`loadCatalogColors(withReusedConnection=False)`**

_No docstring._

**`deleteSpool(databaseId, withReusedConnection=False)`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.MqttManager`

#### class `MqttManager`

<details>
<summary>Methods (14)</summary>

**`isOperational()`**

_No docstring._

**`isMqttPluginAvailable()`**

_No docstring._

**`instanceName()`**

_No docstring._

**`ensureInstanceName()`**

_No docstring._

**`identity()`**

_No docstring._

**`initialize()`**

Takes the OctoPrint-MQTT helpers and subscribes; call from initialize().

**`reconfigure()`**

Takes changed settings; the next tick moves the topics.

**`shutdown()`**

_No docstring._

**`statusInfo()`**

_No docstring._

**`desiredConfigs(identity)`**

Config topic to JSON payload of every entity; empty while discovery is off.

**`publishToolState(toolIndex, eventPayload, force=False)`**

Publishes a tool's state; within the minimum interval only the latest waits.

**`publishAllStates(force=False)`**

_No docstring._

**`handleEvent(eventKey, eventPayload)`**

_No docstring._

**`tick()`**

Runs once a second: keeps the broker in step and sends held-back states.

</details>

### `octoprint_SpoolManagerExtended.PrinterUploadAnalysis`

#### class `TeeStream`

Bases: `io.RawIOBase`

Passes a stream through unchanged and writes a copy of everything read from it to
`copyFile`. `onEnd(complete)` is called exactly once: with True when the source ran dry,
with False when the stream was closed before that.

<details>
<summary>Methods (3)</summary>

**`readable()`**

_No docstring._

**`readinto(buffer)`**

_No docstring._

**`close()`**

_No docstring._

</details>

#### class `PrinterUploadAnalysis`

Remembers the filament usage of gcode files uploaded to a printer's own storage, for
printers that cannot hand such a file back later - a serial printer's SD card: the
serial connector has no download for it. The upload passes through OctoPrint, so a copy
is taken on the way in (wrapUpload), run through the odometer in the background once
FILE_ADDED says the file went to printer storage (onFileAdded), and the result is kept
per file on the printer (filamentFor), across restarts.

The copy is compared with nothing on the printer later: OctoPrint strips comments from
every line it streams to an SD card (serial_comm's process_gcode_line), so the file
there is smaller than the upload. A new upload under the same name replaces the entry,
deleting the file removes it, and so does a transfer that fails (onTransferFailed).

The transfer is also the moment OctoPrint selects the file as the job - before it
fires FILE_ADDED - so the plugin asks for the usage while the copy still waits or is
in the odometer; isAnalysisPending() tells those callers apart from a file that
really has no analysis.

The analysis also keeps support points along the file (usageAtPosition), so that a
print the printer runs by itself and ends early can be booked up to the position in
the file it reported last (M27).

<details>
<summary>Methods (8)</summary>

**`wrapUpload(path, fileObject)`**

Takes a copy of an upload. Returns the file object to hand on to the storage:
`fileObject` itself, or a wrapper that copies while the storage reads it.

**`onFileAdded(storage, path)`**

FILE_ADDED: the copy of a file that went to printer storage is analysed, the copy
of any other upload is dropped.

**`onTransferFailed(path)`**

TransferFailed: the file never got onto the printer complete. OctoPrint fires
FILE_ADDED when a transfer to printer storage starts, not when it ends, so the
analysis is usually stored already - or, for a transfer that fails at once, still
running; _analyseAndStore() checks for that.

**`onFileRemoved(storage, path)`**

_No docstring._

**`filamentFor(path)`**

The per-tool filament usage analysed for a file on the printer, shaped like
OctoPrint's analysis["filament"] without volumes: {"tool0": {"length": 1087.4}}.
Tools the file does not use are absent. None when nothing is known.

**`usageAtPosition(path, filePosition, fileSizeOnPrinter=None)`**

The extrusion per tool up to `filePosition` - bytes into the file on the printer,
as the printer reports it (M27) - shaped like filamentFor(): {"tool0": {"length":
123.4}}. {} before the first extrusion; None when nothing is known for the file,
or it was analysed before positions were recorded.

`fileSizeOnPrinter` tells the firmware's line end apart (see analyse()); without
it, or when it does not fit, DEFAULT_LINE_END_BYTES is assumed.

**`isAnalysisPending(path)`**

Whether the usage of a file on the printer is still on its way: its copy waits
for FILE_ADDED or is in the odometer. filamentFor() knows nothing yet, but will
once this is False.

**`analyse(gcodePath)`**

Per-tool extrusion of a gcode file, counted the way a streamed print is, and the
support points that map a position in the file on the printer back to the
extrusion up to there: (filament, positions).

OctoPrint streams every line to the card as strip_comment(line).strip() plus a
line end the firmware chooses (Marlin: two bytes), so a point is [content bytes,
lines, extrusion per tool] and the line end is derived from the size of the file
on the printer when a position is looked up.

</details>

### `octoprint_SpoolManagerExtended.U1RfidManager`

#### class `U1RfidManager`

<details>
<summary>Methods (9)</summary>

**`initialize()`**

_No docstring._

**`shutdown()`**

_No docstring._

**`refresh()`**

Re-evaluates the detection chain and starts/stops the reader accordingly. Called
on startup, after settings changes and whenever the printer connection changes -
without this a connection switch would leave the reader talking to the old host.

**`evaluateDetectionChain()`**

Runs the four detection stages. Capability decides, model only informs: the
feature unlocks on `filament_detect` being present, so U1-like hardware and
future models keep working. Never a firmware version check - the paxx12 version
is not exposed over the API at all.

That is a statement about THIS device, not a project-wide rule: OctoScale does
publish a version over /version and is gated on it (see
common/OctoScaleFirmware.py). Here there is nothing to gate on, so capability
detection is the only option available.

**`isSupported()`**

_No docstring._

**`isOperational()`**

_No docstring._

**`getStatus()`**

_No docstring._

**`getUnknownTags()`**

_No docstring._

**`testConnection()`**

Settings "Test connection" button: re-runs the chain and, on success, reports all
channels with their tags so it is immediately visible whether tags are read at
all. Short timeout, never blocks the UI.

</details>

#### Functions

<details>
<summary>Functions (4)</summary>

**`normalizeCardUid(cardUid)`**

Turns the firmware's CARD_UID into a stable hex string ("A1B2C3D4").

CARD_UID is a *byte array* (list[int]) per the firmware spec - an empty channel
reports plain `0`, which makes it look like an integer, so both shapes are handled.
This is the single place UID normalization happens: lookup and teaching must produce
identical strings or nothing will ever match.

Returns None when no tag is present.

**`isPlausibleTagUid(normalizedUid)`**

True when a normalized hex UID has a length a real tag can actually have.

This exists because a reader can report success on a *partial* UID: the OctoScale
firmware's NFC-A anticollision runs in two cascade levels, and an abort in the second
one leaves a 3-byte fragment of a 7-byte UID that is still reported as a good read.
Such a fragment is not merely cosmetic - it derives a DIFFERENT rfidTagKey than the
same tag's full UID ("04A1B2" -&gt; "A1B2" instead of "04A1B2C3D4E5F6"), so storing
it would bind the spool to a key the tag will never present again, and the tag
would never be found.

deriveRfidTagKey() alone cannot catch this: it only requires 4 hex characters, which a
truncated UID has. Callers that persist a derived key must check this first.

**`deriveRfidTagKey(normalizedUid)`**

Derives the stable per-spool matching key from an already-normalized hex UID
(see normalizeCardUid()): the whole UID for 7- and 8-byte UIDs, the last
RFID_TAG_KEY_LENGTH hex characters for everything else.

4-byte UIDs - PRELIMINARY: Snapmaker spools carry two physical RFID tags, one per
side, and the U1 reader only sees whichever side faces it. Live testing (4/4
spools, both sides read and compared) showed the full 8-character CARD_UID differs
between the two tags of the same physical spool, but the last 4 hex characters
were identical on both - that suffix is what this function extracts, and what
loadSpoolByRfidTagKey() matches on instead of the full UID. Only 16 bits of key
space (65536 possible values): a COLLISION IS POSSIBLE if many spools get taught
in - an accepted limitation for typical collection sizes; the teach-in flow warns
if the derived key already resolves to a different spool rather than silently
overwriting.

7- and 8-byte UIDs (NTAG stickers, NFC-V tags) are matched on the whole UID.
Observed on real hardware: seven of eight NTAG stickers seen shared their last
three UID bytes, so all seven derived the same 4-character suffix key and resolved
to the one spool that had been taught in with any of them - on the U1 that
auto-selected the wrong spool for a tool. A spool is expected to carry a single
such tag, so there is no second side a suffix would have to bridge. Keys taught in
under the old suffix rule no longer match these tags; such a tag reports as unknown
and has to be taught in again. Deliberately no suffix fallback: that fallback is
exactly what picked the wrong spool.

This key is intentionally NOT stored in SpoolModel.code - code is a free-text
bar/QR-code field a spool may already use for its own, unrelated serial number.

**`extractTagMetadata(channelInfo)`**

Picks the filament metadata out of one filament_detect.info entry, dropping values
the firmware uses as "unset" so they never end up prefilled.

</details>

### `octoprint_SpoolManagerExtended.WrappedLoggingHandler`

#### class `WrappedLoggingHandler`

Bases: `StreamHandler`

<details>
<summary>Methods (1)</summary>

**`emit(record)`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended`

#### class `SpoolmanagerPlugin`

Bases: `SpoolManagerAPI`, `octoprint.plugin.SimpleApiPlugin`, `octoprint.plugin.SettingsPlugin`, `octoprint.plugin.AssetPlugin`, `octoprint.plugin.TemplatePlugin`, `octoprint.plugin.StartupPlugin`, `octoprint.plugin.ShutdownPlugin`, `octoprint.plugin.EventHandlerPlugin`

<details>
<summary>Methods (26)</summary>

**`initialize()`**

_No docstring._

**`checkRemainingFilament(forToolIndex=None, shouldWarn=True)`**

Checks if all spools or single spool includes enough filament
:param forToolIndex check only for the provided toolIndex
@param shouldWarn: can be set to 'False' if warnings should not be sent to the user

**Returns:** see

**`set_temp_offsets(toolIndex, spoolModel)`**

_No docstring._

**`clear_temp_offsets()`**

_No docstring._

**`commitOdometerData(printStatus=None, printDuration=None)`**

_No docstring._

**`api_getSelectedSpoolInformations()`**

Returns the current extruded filament for each tool

**Returns:** array of spoolData-object ....

**`api_getExtrusionAmount()`**

Returns the current extruded filament for each tool

**Returns:** array of ....

**`api_getLastPrintJobUsage()`**

Returns a per-tool filament usage/cost snapshot of the most recently booked print
job (success, failed or canceled - never a pause), taken inside commitOdometerData()
before the odometer reset. Covers both odometer-tracked and sliced-metadata-fallback
usage, so external consumers don't lose usage to either the odometer reset race or
the fallback being invisible on api_getExtrusionAmount(). Returns None if no print
has been booked yet in this session.

Each tool's usage is the whole job's: what pauses and mid-print spool changes
booked along the way is included. tools[i]["spools"] lists the spools behind
that sum in order of first use, each once; the identity fields of tools[i]
describe the spool used last.

**Returns:** dict, or None

**`api_getJobFilamentUsage(origin=None, path=None)`**

The sliced filament usage per tool of a job file, by the printer's physical tools,
shaped like OctoPrint's analysis["filament"]:
{"tool3": {"length": 42117.06, "volume": 101.2}}. Tools the job does not use are
absent. Without arguments: the current job - or, once the printer has cleared it,
the job started last.

It differs from the file's own analysis where that one is wrong: a printer-storage
job on a Moonraker printer is read per extruder from Moonraker (the connector files
every job under tool0, see _getFilamentFromMoonraker), and other printer-storage
files are read from the file on the printer.

**Returns:** dict, or None when nothing is known

**`on_after_startup()`**

_No docstring._

**`on_shutdown()`**

_No docstring._

**`get_sorting_key(context=None)`**

_No docstring._

**`on_filePreprocessor(path, file_object, links=None, printer_profile=None, allow_overwrite=True, *args, **kwargs)`**

_No docstring._

**`on_sentGCodeHook(comm_instance, phase, cmd, cmd_type, gcode, *args, **kwargs)`**

_No docstring._

**`on_receivedGCodeHook(comm_instance, line, *args, **kwargs)`**

_No docstring._

**`on_event(event, payload)`**

_No docstring._

**`get_settings_restricted_paths()`**

_No docstring._

**`on_settings_save(data)`**

_No docstring._

**`is_api_protected()`**

_No docstring._

**`on_api_get(request)`**

_No docstring._

**`get_settings_defaults()`**

_No docstring._

**`get_template_configs()`**

_No docstring._

**`is_template_autoescaped()`**

_No docstring._

**`get_assets()`**

_No docstring._

**`get_update_information()`**

_No docstring._

**`register_custom_events(*args, **kwargs)`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.api.SpoolManagerAPI`

#### class `SpoolManagerAPI`

Bases: `octoprint.plugin.BlueprintPlugin`

<details>
<summary>Methods (65)</summary>

**`is_blueprint_csrf_protected()`**

_No docstring._

**`spoolmanDbVendors()`**

Route: `GET /spoolmanDbVendors`

_No docstring._

**`spoolmanDbMaterials()`**

Route: `GET /spoolmanDbMaterials`

_No docstring._

**`spoolmanDbProducts()`**

Route: `GET /spoolmanDbProducts`

_No docstring._

**`spoolmanDbRefresh()`**

Route: `POST /spoolmanDbRefresh`

_No docstring._

**`tigerTagIdsStatus()`**

Route: `GET /tigerTagIdsStatus`

_No docstring._

**`tigerTagIdsRefresh()`**

Route: `POST /tigerTagIdsRefresh`

_No docstring._

**`loadSelectedSpools()`**

_No docstring._

**`sampleCSV()`**

Route: `GET /sampleCSV`

_No docstring._

**`allowed_to_print()`**

Route: `GET /allowedToPrint`

_No docstring._

**`start_print_confirmed()`**

Route: `GET /startPrintConfirmed`

_No docstring._

**`select_spool()`**

Route: `PUT /selectSpool`

_No docstring._

**`getSpoolById(databaseId)`**

Route: `GET /spool/<int:databaseId>`

_No docstring._

**`getSpoolByCode(code)`**

Route: `GET /spool/byCode/<string:code>`

_No docstring._

**`updateMeasuredWeight(databaseId)`**

Route: `PUT /spool/<int:databaseId>/measuredWeight`

_No docstring._

**`createSpool()`**

Route: `POST /spool`

_No docstring._

**`invalidateOctoScaleFirmwareCache()`**

_No docstring._

**`getOctoScaleFirmwareVerdict(baseUrl, forceRecheck=False)`**

_No docstring._

**`testOctoScaleConnection()`**

Route: `PUT /octoscale/testConnection`

_No docstring._

**`getOctoScaleFirmwareStatus()`**

Route: `GET /octoscale/firmwareStatus`

_No docstring._

**`getOctoScaleWeight()`**

Route: `GET /octoscale/weight`

_No docstring._

**`tareOctoScale()`**

Route: `POST /octoscale/tare`

_No docstring._

**`getOctoScaleNfcStatus()`**

Route: `GET /octoscale/nfc`

_No docstring._

**`writeOctoScaleTag()`**

Route: `POST /octoscale/writeTag`

_No docstring._

**`getOctoScaleWriteStatus()`**

Route: `GET /octoscale/writeStatus`

_No docstring._

**`getOctoScaleTagKeyStatus()`**

Route: `GET /octoscale/tagKeyStatus`

_No docstring._

**`readOctoScaleTag()`**

Route: `POST /octoscale/readTag`

_No docstring._

**`teachOctoScaleRfidTagKey()`**

Route: `POST /octoscale/teachRfidTagKey`

_No docstring._

**`getOpenPrintTagPayload(databaseId)`**

Route: `GET /spool/<int:databaseId>/openPrintTagPayload`

_No docstring._

**`getTigerTagResolution(databaseId)`**

Route: `GET /spool/<int:databaseId>/tigerTagResolution`

_No docstring._

**`getU1RfidStatus()`**

Route: `GET /u1Rfid/status`

_No docstring._

**`testU1RfidConnection()`**

Route: `POST /u1Rfid/test`

_No docstring._

**`getU1RfidUnknownTags()`**

Route: `GET /u1Rfid/unknownTags`

_No docstring._

**`selectSpoolForTool(toolIndex, databaseId, source='request')`**

_No docstring._

**`selectSpoolByQRCode(databaseId)`**

Route: `GET /selectSpoolByQRCode/<string:databaseId>`

_No docstring._

**`generateSpoolQRCode(databaseId)`**

Route: `GET /generateQRCode/<string:databaseId>`

_No docstring._

**`generateSpoolQRCodeHTMLView(databaseId)`**

Route: `GET /generateQRCodeView/<string:databaseId>`

_No docstring._

**`importSpoolData()`**

Route: `POST /importCSV`

_No docstring._

**`downloadDatabase()`**

Route: `GET /downloadDatabase`

_No docstring._

**`createDatabaseBackup()`**

Route: `PUT /createDatabaseBackup`

_No docstring._

**`downloadDatabaseBackup()`**

Route: `GET /downloadDatabaseBackup`

_No docstring._

**`createImportBackup()`**

Route: `PUT /createImportBackup`

_No docstring._

**`exportDatabaseDump()`**

Route: `GET /exportDatabaseDump`

_No docstring._

**`importDatabaseDump()`**

Route: `POST /importDatabaseDump`

_No docstring._

**`importDatabaseFile()`**

Route: `POST /importDatabaseFile`

_No docstring._

**`deleteDatabase(databaseType)`**

Route: `POST /deleteDatabase/<string:databaseType>`

_No docstring._

**`copyDatabase()`**

Route: `POST /copyDatabase`

_No docstring._

**`loadDatabaseMetaData()`**

Route: `GET /loadDatabaseMetaData`

_No docstring._

**`getDatabaseInfo()`**

Route: `GET /databaseInfo`

_No docstring._

**`upgradeDatabaseScheme()`**

Route: `PUT /upgradeDatabaseScheme`

_No docstring._

**`migrateFromLegacySpoolManager()`**

Route: `PUT /migrateFromLegacySpoolManager`

_No docstring._

**`legacyDatabasePreview()`**

Route: `GET /legacyDatabasePreview`

_No docstring._

**`legacySettingsComparison()`**

Route: `GET /legacySettingsComparison`

_No docstring._

**`applyLegacySettings()`**

Route: `PUT /applyLegacySettings`

_No docstring._

**`dismissLegacyMigration()`**

Route: `PUT /dismissLegacyMigration`

_No docstring._

**`undoLegacyMigration(undoKind)`**

Route: `PUT /undoLegacyMigration/<string:undoKind>`

_No docstring._

**`testDatabaseConnection()`**

Route: `PUT /testDatabaseConnection`

_No docstring._

**`confirmDatabaseConnectionProblem()`**

Route: `PUT /confirmDatabaseProblemMessage`

_No docstring._

**`exportSpoolsData(exportType)`**

Route: `GET /exportSpools/<string:exportType>`

_No docstring._

**`exportInventoryReport()`**

Route: `GET /exportInventoryReport`

_No docstring._

**`loadAllSpoolsByQuery()`**

Route: `GET /loadSpoolsByQuery`

_No docstring._

**`getSelectedSpools()`**

Route: `GET /loadSelectedSpools`

_No docstring._

**`loadNextSpoolId()`**

Route: `GET /nextSpoolId`

_No docstring._

**`saveSpool()`**

Route: `PUT /saveSpool`

_No docstring._

**`deleteSpool(databaseId)`**

Route: `DELETE /deleteSpool/<int:databaseId>`

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.api.Transformer`

#### Functions

<details>
<summary>Functions (3)</summary>

**`calculateRemainingWeight(usedWeight, totalWeight)`**

_No docstring._

**`transformSpoolModelToDict(spoolModel)`**

_No docstring._

**`transformAllSpoolModelsToDict(allSpoolModels)`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.common.CSVExportImporter`

#### class `CSVColumn`

<details>
<summary>Methods (2)</summary>

**`getCSV(spoolModel)`**

_No docstring._

**`parseAndAssignFieldValue(fieldValue, printJobModel, errorCollection, lineNumber)`**

_No docstring._

</details>

#### class `DefaultCSVFormattorParser`

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

_No docstring._

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, printJobModel, errorCollection, lineNumber)`**

_No docstring._

</details>

#### class `DateTimeCSVFormattorParser`

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

_No docstring._

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, printJobModel, errorCollection, lineNumber)`**

_No docstring._

</details>

#### class `NumberCSVFormattorParser`

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

_No docstring._

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, spoolModel, errorCollection, lineNumber)`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (3)</summary>

**`transform2CSV(allJobs)`**

_No docstring._

**`parseCSV(csvFile4Import, updateParsingStatus, errorCollection, logger, deleteAfterParsing=True)`**

_No docstring._

**`createSampleSpoolModel()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.common.ErrorMessages`

#### Functions

<details>
<summary>Functions (4)</summary>

**`classifyConnectionError(exception)`**

Maps a database connection exception onto one of a fixed set of sentences.

Used by the diagnostic endpoints (testDatabaseConnection), where a generic "it failed"
would make the feature useless: the point of pressing "Test connection" is to learn WHY.
The user typed the host, port and user name themselves, so they need the failure class -
not those values read back to them together with the driver's internals.

**`userFacingError(action, hint=None)`**

The default: name the operation that failed, point at the log for the detail.

`action` is a short noun phrase describing what was attempted, e.g. "create the database
backup". `hint` adds one sentence the user can act on, when there is one.

**`outdatedSchemeError(action, databaseKind, databaseVersion, pluginVersion, isDatabaseInUse)`**

For an operation that failed on a database whose scheme is older than the plugin's.

`databaseKind` is "internal" or "external". The steps depend on `isDatabaseInUse`: the
'Upgrade database scheme' button, like the automatic upgrade at startup, only works on the
database in use, so a database that is not in use has to be selected and saved first.

**`classifyFetchError(exception)`**

Reduces a download failure to its class, for the cache status fields.

str(requests.RequestException) carries the whole urllib3 chain: the source URL, the
resolved address, the port and the underlying OS error. The status dicts that hold this
are returned by the SpoolmanDB and TigerTag endpoints, and the settings dialog only ever
displays `status`, `vendor_count` and the counts - so there is nothing to lose by
reporting the class instead, and the full exception is logged either way.

Returns None for None, so a caller can pass an absent error straight through.

</details>

### `octoprint_SpoolManagerExtended.common.EventBusKeys`

#### class `EventBusKeys`

### `octoprint_SpoolManagerExtended.common.FilamentDatabaseService`

#### class `FilamentDatabaseService`

<details>
<summary>Methods (5)</summary>

**`build_index(records)`**

_No docstring._

**`ensure_index(ttl_days=1, force=False)`**

_No docstring._

**`vendors(ttl_days=1)`**

_No docstring._

**`materials(vendor, ttl_days=1)`**

_No docstring._

**`products(vendor, material, ttl_days=1)`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.common.FilamentTagBinary`

#### Functions

<details>
<summary>Functions (13)</summary>

**`extract_slice(data, pos, length)`**

Bytes at pos, or None when the data is too short - never a truncated slice.

Python would happily return fewer bytes than asked for, which is how a short tag turns
into a wrong parse instead of a rejection. Parsers use this directly to check magic
numbers.

**`extract_string(data, pos, length)`**

Extract a null-terminated ASCII string from the data, or None if out of range.

**`extract_uint16_le(data, pos)`**

Extract a little-endian uint16, or None if out of range.

**`extract_uint16_be(data, pos)`**

Extract a big-endian uint16, or None if out of range.

**`extract_uint24_be(data, pos)`**

Extract a big-endian 24-bit unsigned value, or None if out of range.

Not part of upstream's helper set: TigerTag stores the filament quantity in three bytes,
which struct has no format character for.

**`extract_uint32_le(data, pos)`**

Extract a little-endian uint32, or None if out of range.

**`extract_uint32_be(data, pos)`**

Extract a big-endian uint32, or None if out of range.

**`extract_float_le(data, pos)`**

Extract a little-endian float, or None if out of range.

**`extract_double_le(data, pos)`**

Extract a little-endian float64, or None if out of range.

Separate from extract_float_le: Bambu stores the filament diameter as an 8-byte double,
and reading it with the 4-byte helper returns a plausible-looking but meaningless number
rather than failing.

**`extract_byte(data, pos)`**

Single byte at pos, or None if out of range.

**`extract_uint24_le(data, pos)`**

Extract a little-endian 24-bit unsigned value, or None if out of range.

Used by the OctoScale extended tag format (totalLength/usedLength), which struct has
no format character for.

**`extract_int8(data, pos)`**

Extract a signed byte, or None if out of range.

**`crc8(data, poly=7, init=0)`**

CRC-8, MSB-first, no final XOR - matches the OctoScale firmware's checksum.

Used to verify the OctoScale extended tag format's own integrity byte, distinct from
the (nonexistent) checksums every vendor format here otherwise lacks.

</details>

### `octoprint_SpoolManagerExtended.common.FilamentTagConstants`

#### Functions

<details>
<summary>Functions (9)</summary>

**`elegooMaterial(materialId, modifierId)`**

(typeName, [modifiers]) for an Elegoo material pair, or None if unknown.

**`setTigerTagIdService(service)`**

Registers the live TigerTagIdService so lookups prefer its auto-updated tables
over the static fallback snapshot. Called once from __init__.py after construction.

**`tigerTagLabel(sectionName, identifier)`**

Label for a TigerTag id, or None when the id is not in the live/shipped table.

**`tigerTagIdForLabel(sectionName, label)`**

Reverse lookup for writing: label -&gt; id, or None when no entry matches. Callers
must treat None as "omit this field from the payload", not as an error - TigerTag's
brand/material tables are curated and will not cover every vendor/material string a
user has typed into SpoolManager.

**`tigerTagColorCountForAspect(aspectLabel)`**

Colour count a TigerTag aspect states (2 or 3), or None for any other aspect.

**`tigerTagAspectLabelForFinish(finish)`**

Aspect label to look up for a spool's finish: TigerTag's spelling where it
differs, otherwise the finish itself (a custom finish text included).

**`tigerTagFinishForAspect(aspectLabel)`**

Spool finish for a TigerTag aspect label: the predefined finish key where one
matches, the label itself as a custom finish otherwise, None for "no aspect".

**`tigerTagDiameterMm(diameterId)`**

Nominal diameter in mm; falls back to 1.75 when the id is unknown.

**`tigerTagWeightGrams(measure, unitId)`**

Filament quantity in grams, or None when the tag states it as a length.

The measure field is a bare number - the unit lives in a separate id. Assuming grams
would be wrong by a factor of 1000 for a tag that says kilograms, so an unknown or
non-mass unit returns None and leaves the weight unset instead of guessing.

</details>

### `octoprint_SpoolManagerExtended.common.FilamentTagKeys`

#### class `FilamentTagKeyStore`

Validated vendor keys, built from the plugin settings.

A key that is absent or does not match its checksum yields None, which disables the
parser that needs it - exactly as upstream does. Parsers therefore switch themselves
off instead of the registry filtering them, which keeps the dispatch free of special
cases.

<details>
<summary>Methods (3)</summary>

**`get(name)`**

Validated key bytes, or None when unset/invalid.

**`has(name)`**

_No docstring._

**`statuses()`**

{keyName: status} for the settings UI. Never contains key material.

</details>

#### Functions

<details>
<summary>Functions (3)</summary>

**`keyStatus(name, value)`**

(status, keyBytes) for one entry. keyBytes is None unless the status is ok.

**`deriveSnapmakerKeys(uid, keyType='a')`**

The 16 per-sector Crypto1 keys for a Snapmaker tag, derived from its UID.

uid must be the RAW UID BYTES, not a hex string - hashing the text form yields keys
that look fine and authenticate against nothing.

Returns a list of 16 lowercase 12-character hex strings, the wire form the reader
expects, or None when no UID is available.

**`deriveBambuKeys(uid, salt)`**

The 16 per-sector key A values for a Bambu tag, via HKDF-SHA256 over its UID.

Returns None when no salt is configured, which is the normal state for anyone who has
not entered one - the caller then skips the parser.

</details>

### `octoprint_SpoolManagerExtended.common.FilamentTagModel`

#### class `TagType`

#### class `ScanResult`

<details>
<summary>Methods (2)</summary>

_property_ **`uidHex()`**

_No docstring._

**`to_dict()`**

_No docstring._

</details>

#### class `GenericFilament`

One filament as read off a tag, normalized across all vendor formats.

<details>
<summary>Methods (3)</summary>

_property_ **`rgba()`**

_No docstring._

**`to_dict()`**

_No docstring._

_staticmethod_ **`generate_unique_id(*args)`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (3)</summary>

**`tagTypeFromOctoScale(tagTypeString)`**

_No docstring._

**`tagTypeFromSak(sak)`**

_No docstring._

**`to_rgba(argb)`**

0xAARRGGBB -&gt; 0xRRGGBBAA.

</details>

### `octoprint_SpoolManagerExtended.common.FilamentTagNdef`

#### class `NdefRecord`

<details>
<summary>Methods (1)</summary>

**`uriText()`**

Decoded URI for a well-known URI record, else None.

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`parseNdefRecords(dataBuffer)`**

(errorCode, [NdefRecord]) for the raw page dump of an NTAG/Ultralight tag.

</details>

### `octoprint_SpoolManagerExtended.common.FilamentTagParsers`

#### class `OpenSpoolTagParser`

OpenSpool's NDEF/JSON record - the open format this plugin also writes.

The NDEF/TLV parsing itself is carrier-independent (parseNdefRecords locates the
capability container by scanning rather than assuming a fixed offset - Page 3 on
NTAG, Block 0 on NFC-V - see FilamentTagNdef.py), so this same logic also backs
OpenSpoolNfcvTagParser below for the NFC-V carrier. Only the accepted tag_type
differs per subclass.

<details>
<summary>Methods (1)</summary>

**`parseTag(scanResult, data)`**

_No docstring._

</details>

#### class `OpenSpoolNfcvTagParser`

Bases: `OpenSpoolTagParser`

OpenSpool's NDEF/JSON record, written onto an NFC-V (ISO15693) tag instead of NTAG.

Same on-tag format as OpenSpoolTagParser (see its docstring) - the NDEF/TLV layer this
plugin's Ndef.parseNdefRecords() implements locates the capability container by
scanning rather than assuming NTAG's fixed Page-3/offset-16 position, so it already
handles NFC-V's CC-at-Block-0/NDEF-at-Block-1 layout unchanged. Confirmed against the
firmware's NFC-V OpenSpool writer (pn5180WriteNfcvOpenSpool): same short-record MIME
"application/json" header on both carriers, no per-carrier framing difference to
account for here.

#### class `OpenPrintTagParser`

OpenPrintTag's CBOR/NDEF record (NFC-V only) - see common/OpenPrintTag.py.

Unlike the other NFC-V formats, this one carries no SpoolManager databaseId - matching
an already-known spool happens via the tag's own UID (rfidTagKey), same as OpenSpool
and every other vendor format without an id field.

OpenPrintTag.py's decodePayload()/fieldsToSpoolValues() do the actual CBOR decoding
and field-name mapping; this class only extracts the NDEF payload and adapts the
result into a GenericFilament. Fields the spec has no equivalent for (colorName,
remainingWeight, ...) simply never appear in fieldsToSpoolValues()'s output - see
OpenPrintTag.UNMAPPED_FIELD_NAMES for the authoritative list.

<details>
<summary>Methods (1)</summary>

**`parseTag(scanResult, data)`**

_No docstring._

</details>

#### class `SpoolEaseTagParser`

SpoolEase encodes the spool into a tag.spoolease.io URL in an NDEF URI record.

<details>
<summary>Methods (1)</summary>

**`parseTag(scanResult, data)`**

_No docstring._

</details>

#### class `AnycubicTagParser`

Anycubic's own binary page layout - fixed offsets, no NDEF involved.

Ported from src/tag/anycubic/processor.py, itself adapted from
https://github.com/DnG-Crafts/ACE-RFID.

<details>
<summary>Methods (1)</summary>

**`parseTag(scanResult, data)`**

_No docstring._

</details>

#### class `ElegooTagParser`

Elegoo's binary layout, offset by a fixed 0x40 header.

Ported from src/tag/elegoo/processor.py.

<details>
<summary>Methods (1)</summary>

**`parseTag(scanResult, data)`**

_No docstring._

</details>

#### class `QidiTagParser`

Qidi's Mifare Classic layout, read from sector 1.

Ported from src/tag/qidi/processor.py, itself adapted from
https://github.com/TinkerBarn/BoxRFID.

Unlike every other parser here this one runs on tags protected by the *factory* key
(FFFFFFFFFFFF), which is not a secret and which every blank Classic tag also carries.
Authentication therefore proves nothing, and recognition has to come entirely from the
content being plausible. That is why the checks below are stricter than the upstream
parser's and why this parser is registered last: a genuinely blank tag is all zeroes
and must be rejected, not read as "PLA, black, 0 g".

<details>
<summary>Methods (1)</summary>

**`parseTag(scanResult, data)`**

_No docstring._

</details>

#### class `KeyedClassicTagParser`

Shared base for Mifare Classic parsers whose sectors are not on the factory key.

Each subclass names the settings entry holding its key. Without a valid entry the
parser disables itself and authenticationKeys() returns None, which the dispatch reads
as "skip me" - the same self-disabling behaviour OpenRFID has, kept deliberately so the
registry needs no filtering and the dispatch no special case.

NO KEY MATERIAL IS SHIPPED. See FilamentTagKeys for the reasoning.

<details>
<summary>Methods (1)</summary>

**`authenticationKeys(scanResult)`**

Per-sector key A values (16 x 12 hex chars), or None when unavailable.

</details>

#### class `TigerTagTagParser`

TigerTag's raw page layout (no NDEF).

Ported from TigerTag-Project/TigerTag-SDK-Python (`tigertag/tag.py`), Apache-2.0,
Copyright TigerTag Corp. 2025-2026. The specification carries an explicit, irrevocable
permission to implement it; see THIRD_PARTY_NOTICES.md and
3rdPartySoftware/TigerTag-SDK-Python/LICENSE.

Three things differ from every other parser here and are easy to get wrong:
  - all multi-byte values are BIG-endian, where the other formats are little-endian,
  - offsets are relative to the start of user memory (page 4), so the page-0 dump the
    reader returns has to be advanced by 16 bytes first,
  - the weight is a bare number whose unit lives in a separate id field: reading it as
    grams is wrong by a factor of 1000 whenever the tag says kilograms.

Unlike every other vendor format here, TigerTag keeps a remaining amount
(measure_available, +76, "updated by Tiger Scale" in the SDK) next to the nominal one,
and a free-text message (+48). OctoScale writes the spool's remaining weight and
display name there.

Colours 2/3 (+36, +40, RGB) have no presence flag. A non-zero value counts, and so
does an aspect that states the colour count ("Bicolor", "Tricolor", "Rainbow") - TagFormats
writes it as the second aspect, because without it a black second colour reads as
none. TD (+44) is stored x10, 1-1000 valid, 0 undefined. Colour 1's alpha below 255
reads as transparent; a Rainbow aspect over three black colours as "rainbow".

<details>
<summary>Methods (1)</summary>

**`parseTag(scanResult, data)`**

_No docstring._

</details>

#### class `BambuTagParser`

Bambu Lab's Mifare Classic layout.

Written against the format description in Bambu-Research-Group/RFID-Tag-Guide
(BambuLabRfid.md). That repository carries no licence, so nothing is copied from it -
this is an independent implementation from the documented field offsets, which are
factual interoperability information about someone else's data format.

Needs a salt the user supplies; none ships with this plugin, and without one the parser
disables itself and never claims a tag.

Little-endian throughout (unlike TigerTag). Two details bite otherwise: the diameter is
an 8-byte double, not a float, and the drying time is already in hours.

<details>
<summary>Methods (2)</summary>

**`authenticationKeys(scanResult)`**

Per-sector key A values, or None when no salt is configured.

Key B is not derived: on these tags it is all zeroes and carries nothing, so asking
for it would only cost a re-selection per sector after every key A failure.

**`parseTag(scanResult, data)`**

_No docstring._

</details>

#### class `SnapmakerTagParser`

Snapmaker's Mifare Classic layout.

Ported from paxx12-snapmaker-u1/spool-link-apps (GPL-3.0), file
android-app/app/src/main/java/dev/pages/paxx12/spoollink/formats/SnapmakerFormat.kt
(repository state 2026-07-30); type tables completed from Snapmaker/u1-klipper.
Combined into this AGPLv3 work; see THIRD_PARTY_NOTICES.md,
3rdPartySoftware/spool-link-apps/LICENSE and 3rdPartySoftware/u1-klipper/LICENSE.

The sector keys are derived from the tag's own UID (see
FilamentTagKeys.deriveSnapmakerKeys) - there is no shared secret, so this parser needs
no configuration and is always available.

Offsets below are absolute into the full 1K image with sector trailers left in place,
which is what the reader returns.

<details>
<summary>Methods (2)</summary>

**`authenticationKeys(scanResult)`**

Per-sector key A values for this tag, as 16 hex strings.

**`parseTag(scanResult, data)`**

_No docstring._

</details>

#### class `OctoScaleExtendedTagParser`

OctoScale's own extended format on Mifare Classic 1K.

Layout confirmed against a real tag (databaseId 37, written and read back by the
firmware author, CRC and every field independently recomputed here). Versions 1-3 are
purely additive - no offset moves and no field changes meaning between them - except
for the CRC coverage, which grows with each version and is the one place a v2 reader
would break on a v3 tag if it used the wrong length.

v5 adds dryingTemperature/dryingTime/td in the free tail of block 17. It is the first
version that does NOT grow the CRC: block 17 has never been covered (v3 already put
its minute-of-day fields there unprotected), so extending coverage would need a fourth
non-contiguous range and would invalidate every existing v4 tag. Deliberate, and
pinned by test_v5_crc_coverage_is_unchanged_from_v4.

Like Qidi, this format sits on the Mifare factory key (FFFFFFFFFFFF), which every
blank Classic tag also accepts - authentication proves nothing here. Recognition has
to come entirely from the magic bytes and the CRC, not from having authenticated.

<details>
<summary>Methods (1)</summary>

**`parseTag(scanResult, data)`**

_No docstring._

</details>

#### class `OctoScaleExtendedNtagTagParser`

OctoScale's own extended format on NTAG/Ultralight.

A distinct layout from the Mifare Classic version, not merely a re-offset of it: all
eight string fields sit in one buffer instead of two, remainingWeight/cost/lengths/
dates are present from v1 (no v2/v3 split as on Classic), and the CRC covers a fixed
range regardless of version. Verified byte-for-byte against a real NTAG215 dump
(with an anonymised UID) including its leftover openSpool NDEF JSON past the
commit marker - proof that a write here does not erase the tag first.

This carrier grows by pushing the string buffer further back, which makes the string
start the one thing a version bump must never get wrong: v1 starts it at page 19, v2
inserts colors 2/3 + flags and moves it to 21, v3 inserts drying/td and moves it to
23. Reading a v3 tag with a v2 start would parse the drying bytes as a length-prefixed
string - see the unconditional assignment in parseTag().

Registered ahead of every NDEF parser (see FILAMENT_TAG_PARSERS below): unlike Mifare
Classic, nothing here is sector-authenticated, so whichever parser runs first wins -
and this format's own leftover-NDEF fixture demonstrates the openSpool parser would
otherwise happily misclaim it.

<details>
<summary>Methods (1)</summary>

**`parseTag(scanResult, data)`**

_No docstring._

</details>

#### class `OctoScaleExtendedNfcvTagParser`

OctoScale's own extended format on NFC-V (ISO15693).

The smallest of the three carriers, not just a differently-arranged one: only three
string fields exist (vendor/material/colorName), and remainingWeight, cost, code, the
two length fields and every date field are simply absent from this layout - they are
never on an NFC-V extended tag, not merely unset. Verified against a real ICODE tag
written from SpoolManager and dumped back (databaseId, weights and all three
strings matched the write exactly).

Unlike those, a primary RGB color DOES exist on this carrier (physBuf[10..12],
straddling the block9/block10 boundary at absolute offset 38-40) - it was simply never
read here before a fix confirmed against the firmware source (RED FALCON/
octoscale-46), which affected every version, not just the v3 multi-color extension.

Same magic bytes as Mifare Classic ('O','S'), but at a different absolute position
(block 3, not block 8) - the position identifies the carrier, not the magic.

Capacity is unreliable here: /nfcprobe's capacityBytes for NFC-V is a compile-time
format-budget constant (not a tag attribute, unlike NTAG's), so the read length this
parser gets handed already reflects the reader's actual block walk - it must not be
second-guessed against capacityBytes.

<details>
<summary>Methods (1)</summary>

**`parseTag(scanResult, data)`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (4)</summary>

**`getParser(parserId)`**

_No docstring._

**`parsersForTagClass(tagClass)`**

Parser descriptors for one protocol class, in the order they should be tried.

Order is significant, not cosmetic: a parser whose recognition is only heuristic (Qidi,
which authenticates with the factory key every blank tag accepts) must run after the
ones that can reject a foreign format outright, or it would claim tags that are not
its own. Descriptors without an explicit parser_order keep their registry position.

**`instantiateParser(descriptor, keyStore=None)`**

Build a parser from its registry entry.

Parsers that need a user-supplied key take the store in their constructor and disable
themselves when it holds nothing valid; the keyless ones take no arguments at all. This
keeps the "a parser switches itself off" behaviour in the parser rather than turning the
dispatch into a series of special cases.

**`parseTagData(scanResult, data, parserIds=None, keyStore=None)`**

First parser that recognizes the data wins. Returns (filament, diagnostics).

</details>

### `octoprint_SpoolManagerExtended.common.FilamentTagReader`

#### class `TagReadResult`

Outcome of one raw read.

`retryable` mirrors OpenRFID's (data, retryable) contract and is the only field the
dispatch branches on: True means the tag moved or vanished and another attempt may
work, False means this format/key combination is simply wrong. The firmware's `error`
strings are diagnostics only - they are not part of the contract and may be reworded.

<details>
<summary>Methods (2)</summary>

_property_ **`ok()`**

_No docstring._

**`toDiagnostics()`**

_No docstring._

</details>

#### class `OctoScaleTagReader`

<details>
<summary>Methods (3)</summary>

**`probe()`**

ScanResult for the tag currently on the reader, or None.

**`readRaw(keyA=None, keyB=None, sectors=None)`**

Start a read job and poll it to completion. Returns a TagReadResult.

**`readRawPerSector(keys, sectors=None)`**

Read a Classic tag whose sectors each need a different key.

The firmware contract takes one key A per request, so a tag like Snapmaker - which
derives a separate key for every sector from the tag UID - has to be read one sector
at a time and reassembled here. The result is a full-size image with unread sectors
left as zeroes, so parsers keep indexing absolute offsets into a 1K dump and never
have to know how the bytes were obtained.

Costly by nature (one HTTP round-trip and one re-selection per sector), so it is
used only when the keys actually differ - see the caller.

</details>

### `octoprint_SpoolManagerExtended.common.FilamentTagToSpool`

#### Functions

<details>
<summary>Functions (2)</summary>

**`genericFilamentToSpoolFields(filament, uid=None)`**

Flat dict of SpoolManager field names, ready for the edit dialog / wizard.

Only fields the tag actually carries are included - the frontend applies them with
"never clear an existing value" semantics, so an absent key and an empty value have to
stay distinguishable.

**`diagnosticsFor(filament, uid=None, rfidTagKey=None)`**

Everything the tag said that is not a spool field - shown read-only, never stored.

</details>

### `octoprint_SpoolManagerExtended.common.InventoryReport`

#### Functions

<details>
<summary>Functions (5)</summary>

**`build_database_context_info(databaseSettings, instanceName)`**

Builds a short human-readable string identifying which database the report was
generated from - external DB: host + database name; internal DB: OctoPrint
instance name (Appearance -&gt; Title) + the fixed internal database file name.


**Parameters**

- `databaseSettings`: DatabaseManager.DatabaseSettings (or None)
- `instanceName`: OctoPrint instance name from Appearance settings (may be None/empty)


**Returns:** str

**`extract_report_rows(allSpoolModels)`**

Extracts the report header and rows from the given (already filtered/sorted) spool models.
The Notes column is only included when at least one spool actually has notes.


**Parameters**

- `allSpoolModels`: iterable of SpoolModel (may be None/empty)


**Returns:** tuple (headers: list[str], rows: list[list[str]], hasNotes: bool)

**`build_inventory_report_pdf(allSpoolModels, dbContextInfo='')`**

Builds the inventory report as a landscape A4 PDF. Returns a BytesIO positioned at 0.

**`build_inventory_report_csv(allSpoolModels, dbContextInfo='')`**

Builds the inventory report as CSV (comma-delimited, all fields quoted). Returns str.

**`build_inventory_report_xlsx(allSpoolModels, dbContextInfo='')`**

Builds the inventory report as an .xlsx workbook. Returns a BytesIO positioned at 0.

</details>

### `octoprint_SpoolManagerExtended.common.NoteSanitizer`

Cleans the HTML of a rich-text note before it is stored or sent to the browser.

Only the formatting the note editor (Quill) produces is kept: paragraphs, bold, italic,
underline, strike, colours, lists and links to web and mail addresses. Scripts, event
handlers, images, frames and every other tag or attribute are removed.

#### Functions

<details>
<summary>Functions (2)</summary>

**`normalizeLinkUrl(url)`**

A link without a scheme points to another site, never to the OctoPrint page.

**`sanitizeNoteHtml(html)`**

The note HTML with only the editor's formatting; None stays None.

</details>

### `octoprint_SpoolManagerExtended.common.OctoScaleFirmware`

#### Functions

<details>
<summary>Functions (5)</summary>

**`formatVersion(numbers, suffix=None)`**

_No docstring._

**`parseVersionBody(body)`**

_No docstring._

**`compareToMinimum(version)`**

_No docstring._

**`evaluateVersionBody(body)`**

_No docstring._

**`evaluateUnreachable(errorMessage)`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.common.OctoScaleUrl`

#### Functions

<details>
<summary>Functions (1)</summary>

**`normalizeOctoScaleUrl(baseUrl)`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.common.OctoScaleWeight`

#### Functions

<details>
<summary>Functions (1)</summary>

**`parseWeightBody(body)`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.common.OpenPrintTag`

#### class `UnresolvedFieldKeyError`

Bases: `Exception`

#### class `Float32`

#### Functions

<details>
<summary>Functions (17)</summary>

**`encodeCBOR(value)`**

_No docstring._

**`decodeCBOR(data, offset=0)`**

(value, nextOffset) for one CBOR item starting at offset. Mirror of encodeCBOR's
subset only - just enough to read back what this module (and OctoScale's firmware,
which uses the same subset) can write. Raises ValueError on anything else, which the
caller treats like any other "not a valid tag" outcome.

**`buildNDEFMessage(payload, mimeType=OPENPRINTTAG_MIME_TYPE)`**

_No docstring._

**`isOverUtf8ByteLimit(value, maxBytes)`**

_No docstring._

**`materialTypeIndex(material)`**

_No docstring._

**`spoolModelToFields(spoolModel)`**

_No docstring._

**`fieldsForJson(fields)`**

The field map rendered so it can be serialized as JSON.

Two kinds of value in this map cannot go into JSON as they are: Float32 markers, and the
raw byte strings the spec uses for colours. Only the preview endpoint needs this - the
encoder itself must keep receiving the original values, or the payload silently changes.

**`getUnresolvedFieldNames(fields)`**

_No docstring._

**`getDroppedFieldNames(spoolModel)`**

_No docstring._

**`getTruncatedFieldNames(spoolModel)`**

_No docstring._

**`isEncodingComplete(fields)`**

_No docstring._

**`encodeSection(sectionName, sectionFields)`**

_No docstring._

**`encodeFields(fields)`**

_No docstring._

**`buildTagPayload(spoolModel)`**

_No docstring._

**`decodeMainRegion(mainEncoded)`**

CBOR-decode a main-region byte string into a {fieldName: value} dict.

Unknown integer keys (a future spec revision, or a region written by some other
OpenPrintTag-aware tool) are silently skipped rather than raising - the same
"unmapped fields are absent, not guessed" convention as the write side.

**`decodePayload(ndefPayload)`**

{fieldName: value} for one OpenPrintTag NDEF payload ([meta][main][aux]).

Meta gives the main region's offset/size as CBOR-encoded integers (see
_buildMetaRegion) - both counted from the start of this payload, exactly as written.
aux is decoded for completeness but currently always empty (see UNMAPPED_FIELD_NAMES),
so its fields are not merged into the result.

**`fieldsToSpoolValues(fields)`**

Named OpenPrintTag fields -&gt; a dict of SpoolManager field names/values.

Inverse of the relevant part of spoolModelToFields(): Float32 markers unwrap to plain
floats, primary_color's 3-byte RGB becomes a "#RRGGBB" string, material_type's enum
index becomes the abbreviation text (falling back to material_name/material_type_name
if the tag also carries free text and the enum does not resolve), drying_time converts
minutes back to hours. Fields this plugin has no matching SpoolModel column for (any
key not reachable from FIELD_KEY_MAP) are simply not present in the input and so never
appear here either.

</details>

### `octoprint_SpoolManagerExtended.common.RfidKeyCollision`

#### Functions

<details>
<summary>Functions (5)</summary>

**`isAmbiguous(matchingSpoolCount)`**

True when more than one spool carries the key that was just looked up.

DatabaseManager.loadSpoolByRfidTagKey() resolves this silently by newest-first ordering, so
without this the caller cannot tell a single unambiguous hit from an arbitrary pick between
several equally valid ones.

**`isForeignTagFormat(tagFormat)`**

True when a parser identified the tag as a format that carries no SpoolManager id.

The read path parses the tag itself and therefore knows the format by name - a stronger
answer than the firmware's idSource, and available on the Mifare path too. Anything
unrecognized answers False: an unknown format is an open question, not a foreign tag.

**`isForeignTagPayload(idSource)`**

True when the tag on the reader carries a verified payload that is not ours.

The OctoScale firmware reports "extendedNoId" for a tag whose format it recognized and
verified but which holds no SpoolManager id - TigerTag and OpenPrintTag. Such a tag cannot
legitimately belong to any spool in this database, so a spool found for it was found by
its UID key alone and is a collision, not an identification. This is the signal that catches
the reported case, where a foreign tag resolved to an unrelated spool.

Every other value answers False, including the empty string an unfinished read or an older
firmware sends - an unanswered question must not read as "checked, and it is foreign".

**`isOwnWrite(matchedSpoolKeySource)`**

True when the matched spool's key was taught in by this plugin writing the tag - a
TigerTag or OpenPrintTag the plugin wrote for that very spool. Its format is foreign,
the match is not a coincidence.

**`describeMatch(matchingSpoolCount, idSource=None, tagFormat=None, matchedSpoolKeySource=None)`**

The caveat for one lookup result, as {"foreignTag": bool, "ambiguous": bool}.

Callers supply whichever evidence they have: the read path knows the parsed format, the
write path has only the firmware's idSource, and a lookup from a typed string has neither.
Either source alone is enough to call a tag foreign - they answer the same question from
two directions and never contradict each other for a tag that is genuinely ours.

matchedSpoolKeySource is SpoolModel.rfidTagKeySource of the spool that was found: a key
the plugin taught in after writing the tag itself (isOwnWrite) makes a foreign-format
tag a legitimate match - the plugin writes TigerTag and OpenPrintTag too. Ambiguity is
untouched by it: a second spool sharing the key is still a second spool.

Both flags default to False, which is also what a caller on an older code path produces -
so a missing answer never reads as "this match is fine".

</details>

### `octoprint_SpoolManagerExtended.common.RfidTeachIn`

#### Functions

<details>
<summary>Functions (2)</summary>

**`isLegacySuffixKeyOf(existingKey, newKey)`**

True when existingKey equals what the old suffix rule derives from newKey's UID.

7- and 8-byte UIDs used to be keyed on their last 4 hex characters and are now keyed
on the whole UID (see U1RfidManager.deriveRfidTagKey()). A spool taught in under the
old rule still carries the short key, which such a tag no longer presents. Replacing
it with the full UID upgrades that stale key rather than competing with it, so it is
not blocked as "existing key differs".

**`evaluateTeachIn(newKey, existingKeyOnTargetSpool, conflictingSpoolId, targetSpoolId, force)`**

Decides whether a derived rfidTagKey should be saved onto the target spool.

newKey: the rfidTagKey derived from the just-written tag's UID (may be None if the UID
    was absent/too short - see U1RfidManager.deriveRfidTagKey()).
existingKeyOnTargetSpool: the target spool's current rfidTagKey value, if any.
conflictingSpoolId: databaseId of whatever spool loadSpoolByRfidTagKey(newKey) currently
    resolves to, or None if nothing does.
targetSpoolId: databaseId of the spool the tag was just written for.
force: True to override an existing-key-differs or collision block.

Returns (shouldSave, reason). shouldSave is True only when the caller should write
newKey onto the target spool; reason is always one of the REASON_* constants above and
explains the outcome either way (including the non-error "unchanged"/"taught" cases).

An existing key that is only the legacy suffix form of newKey (isLegacySuffixKeyOf())
does not block: it is replaced without force, and reported as "taught".

</details>

### `octoprint_SpoolManagerExtended.common.SettingsKeys`

#### class `SettingsKeys`

### `octoprint_SpoolManagerExtended.common.StringUtils`

#### Functions

<details>
<summary>Functions (15)</summary>

**`multiple_replace(text, adict)`**

_No docstring._

**`secondsToText(secs)`**

_No docstring._

**`formatTimeDelta(tdelta, fmt='{D:02}d {H:02}h {M:02}m {S:02}s', inputtype='timedelta')`**

_No docstring._

**`compactTimeDeltaFormatter(tdelta, inputtype='timedelta')`**

_No docstring._

**`formatSave(pattern, value, defaultString)`**

_No docstring._

**`formatDateTime(dateTimeValue)`**

_No docstring._

**`formatFloat(floatValue)`**

_No docstring._

**`formatInt(intValue)`**

_No docstring._

**`transformToDateTimeOrNone(dateTimeString)`**

_No docstring._

**`transformFromIsoToDateTimeOrNone(dateTimeString)`**

_No docstring._

**`isEmpty(value)`**

_No docstring._

**`isNotEmpty(value)`**

_No docstring._

**`to_bytes(s_or_u, encoding='utf-8', errors='strict')`**

Make sure ``s_or_u`` is a bytestring.

**`to_unicode(s_or_u, encoding='utf-8', errors='strict')`**

Make sure ``s_or_u`` is a unicode string.

**`to_native_str(s_or_u)`**

Make sure ``s_or_u`` is a 'str'.

</details>

### `octoprint_SpoolManagerExtended.common.TagFormats`

#### Functions

<details>
<summary>Functions (4)</summary>

**`resolveTemperatureRange(spoolModel)`**

_No docstring._

**`getTagFormat(formatId)`**

_No docstring._

**`isSupported(formatId)`**

_No docstring._

**`formatForTagType(tagType, nfcvFormatSetting=None, ntagFormatSetting=None)`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.common.TigerTagIdService`

#### class `TigerTagIdService`

<details>
<summary>Methods (3)</summary>

**`ensure_index(ttl_days=7, force=False)`**

Returns (data-dict-by-section, status-dict). data is never empty on IOError -
it falls back to the shipped snapshot so tag reading/writing degrades to the same
"Unknown(&lt;id&gt;)"/unresolved behaviour as before this service existed, rather than
losing lookups entirely because of a network hiccup.

**`label(section, identifier, ttl_days=7)`**

_No docstring._

**`id_for_label(section, label, ttl_days=7)`**

Reverse lookup: label -&gt; id, case-insensitive exact match. None when no entry
matches - callers must treat that as "field omitted", not an error.

</details>

### `octoprint_SpoolManagerExtended.common.UnverifiableSpoolId`

#### Functions

<details>
<summary>Functions (1)</summary>

**`isSpoolIdUnverifiable(spoolId, occupancy, hasExtendedData, spoolExistsInDatabase)`**

Decides whether the spool id read off a tag should be treated as unverifiable.

spoolId: the id the firmware parsed off the tag, or None when it reported none.
occupancy: the firmware's occupancy verdict ("empty" | "foreign" | "", older firmware omits
    it and the caller passes "").
hasExtendedData: True when the tag carries a self-describing OctoScale payload - that payload
    is magic- and CRC-checked, so an id read from it is trustworthy regardless of occupancy.
spoolExistsInDatabase: True when spoolId resolves to a spool here.

Returns True only when all of: an id was reported, the firmware saw data it could not
identify, the tag carries no verified extended payload, and the id matches no spool in this
database. Any of those failing means the normal (unchanged) handling applies.

</details>

### `octoprint_SpoolManagerExtended.models.BaseModel`

#### class `BaseModel`

Bases: `Model`

#### Functions

<details>
<summary>Functions (1)</summary>

**`make_table_name(model_class)`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.models.PluginMetaDataModel`

#### class `PluginMetaDataModel`

Bases: `BaseModel`

### `octoprint_SpoolManagerExtended.models.SpoolModel`

#### class `SpoolModel`

Bases: `BaseModel`

### `octoprint_SpoolManagerExtended.mqttcore`

Shared MQTT plumbing on top of the OctoPrint-MQTT plugin.

Per-instance topics, a retained online/offline status topic, Home Assistant
discovery configs kept in step with the broker, and a full republish after Home
Assistant or the broker restarts. Keep this file identical in
SpoolManagerExtended, TempETA and MaintenanceManagerProPlus.

#### class `Identity`

Where an instance publishes; equal identities use the same topics.

<details>
<summary>Methods (8)</summary>

_property_ **`topic()`**

The state topic; the other topics of the instance sit below it.

_property_ **`statusTopic()`**

_No docstring._

_property_ **`deviceId()`**

_No docstring._

_property_ **`birthTopic()`**

_No docstring._

_property_ **`configWildcard()`**

_No docstring._

**`configTopic(component, objectId)`**

_No docstring._

**`isConfigTopic(topic)`**

_No docstring._

**`device(product, model, version)`**

The Home Assistant device block of this instance.

</details>

#### class `MqttCore`

Publishing, status and discovery for one plugin instance.

The OctoPrint-MQTT callbacks only queue what arrived; tick() does the work on
the caller's timer thread. Every publish goes out without OctoPrint-MQTT's
queue, whose flush ignores the retained flag of each message.

<details>
<summary>Methods (9)</summary>

**`start(pluginManager, identity, enabled, qos=0, retain=True, lwt=None, legacyTopics=())`**

Takes the helpers and subscribes; call from the plugin's initialize().

**`reconfigure(identity, enabled, qos=0, retain=True)`**

Takes changed settings; the next tick moves the topics.

_property_ **`identity()`**

The identity in use; a reconfigure takes effect with the next tick.

_property_ **`enabled()`**

_No docstring._

_property_ **`available()`**

_No docstring._

**`publish(topic, payload, retained=None)`**

Sends one message; False when MQTT is off or the broker is unreachable.

**`tick(desired=None, reliable=True)`**

Keeps the broker in step; True when the plugin should republish states.

desired maps config topics to payloads (JSON strings); reliable tells
whether the plugin knows all its entities, so stale configs may go.

**`statusInfo()`**

What the settings dialog shows about the connection.

**`shutdown()`**

Marks the instance offline; nothing is published afterwards.

</details>

#### Functions

<details>
<summary>Functions (6)</summary>

**`slugify(value)`**

Lower-case letters, digits and underscores, as used in topics and ids.

**`cleanTopic(value, default)`**

A topic without wildcards and without surrounding blanks or slashes.

**`defaultInstanceName(appearanceName)`**

The title from Settings &gt; Appearance, else the host name.

**`coerceInt(value, default, low, high)`**

A setting as an int within [low, high]; hand-edited values never raise.

**`coerceFloat(value, default, low, high)`**

A setting as a float within [low, high]; hand-edited values never raise.

**`lwtTopic(globalGet)`**

OctoPrint-MQTT's last-will topic, or None when it publishes none.

</details>

### `octoprint_SpoolManagerExtended.newodometer`

#### class `NewFilamentOdometer`

<details>
<summary>Methods (6)</summary>

**`set_g90_extruder(flag=False)`**

_No docstring._

**`reset()`**

_No docstring._

**`reset_extruded_length()`**

_No docstring._

**`processGCodeLine(line)`**

_No docstring._

**`getCurrentTool()`**

_No docstring._

**`getExtrusionAmount()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_AdminDatabaseOperations`

#### class `TestExport`

Bases: `_TwoDatabasesTestCase`

<details>
<summary>Methods (1)</summary>

**`test_exportReadsTheOtherDatabaseWithoutSwitching()`**

_No docstring._

</details>

#### class `TestFailedExport`

Bases: `_TwoDatabasesTestCase`

<details>
<summary>Methods (3)</summary>

**`test_failedExportLeavesTheActiveDatabaseAlone()`**

_No docstring._

**`test_outdatedSchemeIsNamedWithTheSwitchToIt()`**

_No docstring._

**`test_failureOnACurrentSchemeKeepsTheGenericMessage()`**

_No docstring._

</details>

#### class `TestOutdatedActiveDatabaseExport`

Bases: `_TwoDatabasesTestCase`

<details>
<summary>Methods (1)</summary>

**`test_outdatedSchemeOfTheDatabaseInUsePointsAtTheButtonOnly()`**

_No docstring._

</details>

#### class `TestCsvImport`

Bases: `_TwoDatabasesTestCase`

<details>
<summary>Methods (5)</summary>

**`test_importIntoTheOtherDatabaseWithoutSwitching()`**

_No docstring._

**`test_replacingTheOtherDatabaseKeepsTheSelection()`**

_No docstring._

**`test_replacingTheActiveDatabaseResetsTheSelection()`**

_No docstring._

**`test_failedImportStoresNothingAndSaysSo()`**

_No docstring._

**`test_insertSpoolsIsAllOrNothing()`**

_No docstring._

</details>

#### class `TestDelete`

Bases: `_TwoDatabasesTestCase`

<details>
<summary>Methods (1)</summary>

**`test_deleteExternalWithoutSwitching()`**

_No docstring._

</details>

#### class `TestDeleteInternalWithExternalActive`

Bases: `_TwoDatabasesTestCase`

<details>
<summary>Methods (1)</summary>

**`test_deleteInternalEmptiesTheLocalFileNotTheActiveDatabase()`**

_No docstring._

</details>

#### class `TestCopy`

Bases: `_TwoDatabasesTestCase`

<details>
<summary>Methods (1)</summary>

**`test_copyWithoutSwitching()`**

_No docstring._

</details>

#### class `TestRestore`

Bases: `_TwoDatabasesTestCase`

<details>
<summary>Methods (1)</summary>

**`test_replaceRestoreWaitsForAnotherConnectionsTransaction()`**

_No docstring._

</details>

#### class `TestCopiesOfTheLocalFile`

Bases: `_TwoDatabasesTestCase`

<details>
<summary>Methods (2)</summary>

**`test_backupIsACompleteCopy()`**

_No docstring._

**`test_downloadIsACompleteCopy()`**

_No docstring._

</details>

#### class `TestSchemeUpgradeWithExternalActive`

Bases: `_SchemeUpgradeTestCase`

<details>
<summary>Methods (2)</summary>

**`test_localSelectionDoesNotUpgradeTheExternalDatabase()`**

_No docstring._

**`test_metadataNamesTheDatabaseInUseNotTheSelection()`**

_No docstring._

</details>

#### class `TestSchemeUpgradeWithLocalActive`

Bases: `_SchemeUpgradeTestCase`

<details>
<summary>Methods (4)</summary>

**`test_externalSelectionDoesNotUpgradeTheLocalDatabase()`**

_No docstring._

**`test_matchingSelectionUpgradesTheDatabaseInUse()`**

_No docstring._

**`test_withoutSelectionTheDatabaseInUseIsUpgraded()`**

_No docstring._

**`test_metadataNamesTheDatabaseInUse()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_AllowedToPrintWithoutMetadata`

#### class `FakeSettings`

<details>
<summary>Methods (4)</summary>

**`get(keys)`**

_No docstring._

**`get_boolean(keys)`**

_No docstring._

**`set(keys, value)`**

_No docstring._

**`save()`**

_No docstring._

</details>

#### class `FakePrinterProfileManager`

<details>
<summary>Methods (1)</summary>

**`get_current_or_default()`**

_No docstring._

</details>

#### class `FakePlugin`

<details>
<summary>Methods (1)</summary>

**`checkRemainingFilament(forToolIndex=None, shouldWarn=True)`**

_No docstring._

</details>

#### class `TestAllowedToPrintWithoutMetadata`

Bases: `unittest.TestCase`

<details>
<summary>Methods (4)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_toolWithASpoolIsNotReportedAsWithout()`**

_No docstring._

**`test_toolWithoutASpoolIsStillReported()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_Bambu3mfAndOffsets`

Filament usage from Bambu .gcode.3mf files, and the spool temperature offsets.

#### class `FakeSettings`

<details>
<summary>Methods (1)</summary>

**`get_boolean(path, *args, **kwargs)`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (12)</summary>

**`plugin()`**

_No docstring._

**`three_mf(entries)`**

_No docstring._

**`test_first_plate_by_default(plugin)`**

_No docstring._

**`test_selected_plate_and_tool_numbering(plugin)`**

_No docstring._

**`test_invalid_plate_falls_back_to_the_first(plugin)`**

_No docstring._

**`test_plate_without_index_is_used(plugin)`**

_No docstring._

**`test_files_without_usage_give_nothing(plugin, archive)`**

_No docstring._

**`spool_with_offsets(tool=5, bed=-3, enclosure=2)`**

_No docstring._

**`test_spool_offsets_are_applied(plugin)`**

_No docstring._

**`test_only_enabled_and_known_offsets_are_applied(plugin)`**

_No docstring._

**`test_offsets_are_cleared_for_every_tool(plugin)`**

_No docstring._

**`test_nothing_to_clear_without_enabled_offsets(plugin)`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_CSVRoundTrip`

CSV export of spools and the import that reads it back, including its error reports.

#### Functions

<details>
<summary>Functions (15)</summary>

**`write_csv(path, spools)`**

_No docstring._

**`parse(path, delete=False)`**

_No docstring._

**`test_exported_sample_spool_reads_back(tmp_path)`**

_No docstring._

**`test_header_only_file_imports_nothing(tmp_path)`**

_No docstring._

**`test_date_only_values_and_numbers_are_parsed(tmp_path)`**

_No docstring._

**`test_unknown_files_are_rejected(tmp_path)`**

_No docstring._

**`test_missing_mandatory_column(tmp_path)`**

_No docstring._

**`test_missing_mandatory_value(tmp_path)`**

_No docstring._

**`test_bad_numbers_are_reported_escaped(tmp_path)`**

_No docstring._

**`test_unreadable_file_is_reported(tmp_path)`**

_No docstring._

**`test_uploaded_file_is_removed_after_parsing(tmp_path)`**

_No docstring._

**`test_removing_a_vanished_upload_is_ignored(tmp_path)`**

_No docstring._

**`test_value_formatting(parser)`**

_No docstring._

**`test_date_formatting()`**

_No docstring._

**`test_placeholder_values_are_not_assigned(parser)`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_CatalogFilters`

#### class `TestCatalogFilters`

Bases: `unittest.TestCase`

<details>
<summary>Methods (2)</summary>

**`setUp()`**

_No docstring._

**`test_filterMaterialsOnlyContainsMaterialsInDatabase()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_DatabaseConnectionThreads`

#### class `TestConnectionStatePerThread`

Bases: `_DatabaseManagerTestCase`

<details>
<summary>Methods (6)</summary>

**`test_otherThreadsCloseDoesNotDisconnectThisThread()`**

_No docstring._

**`test_otherThreadsCallDoesNotRebindTheModels()`**

_No docstring._

**`test_nestedConnectInTheSameThreadKeepsTheConnection()`**

_No docstring._

**`test_leftoverConnectionIsReplacedOnConnect()`**

_No docstring._

**`test_changedSettingsBindANewDatabase()`**

_No docstring._

**`test_settingsChangedInPlaceAreNoticed()`**

_No docstring._

</details>

#### class `TestMetaInformations`

Bases: `_DatabaseManagerTestCase`

<details>
<summary>Methods (2)</summary>

**`test_metaInformationsLeaveLiveSettingsAndBindingAlone()`**

_No docstring._

**`test_metaInformationsForTheActiveLocalDatabase()`**

_No docstring._

</details>

#### class `TestUpdatedTimestamp`

Bases: `_DatabaseManagerTestCase`

<details>
<summary>Methods (2)</summary>

**`test_saving_a_spool_refreshes_updated()`**

_No docstring._

**`test_a_refused_save_leaves_updated_alone()`**

_No docstring._

</details>

#### class `TestSaveOutcome`

Bases: `_DatabaseManagerTestCase`

<details>
<summary>Methods (4)</summary>

**`test_versionConflict()`**

_No docstring._

**`test_deletedSpool()`**

_No docstring._

**`test_noConnectionIsADatabaseError()`**

_No docstring._

**`test_failedWriteIsNotReportedAsSaved()`**

_No docstring._

</details>

#### class `TestErrorMessagePerThread`

Bases: `_DatabaseManagerTestCase`

<details>
<summary>Methods (2)</summary>

**`test_otherThreadsConnectDoesNotClearThisThreadsError()`**

_No docstring._

**`test_otherThreadsErrorDoesNotReplaceThisThreadsError()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_DatabaseManager`

#### class `TestLoadSpool`

Bases: `unittest.TestCase`

<details>
<summary>Methods (6)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_existingSpoolIsLoadedById()`**

_No docstring._

**`test_unknownDatabaseIdReturnsNoneWithoutError()`**

_No docstring._

**`test_databaseIdMayBeAString()`**

_No docstring._

**`test_deletedSpoolReturnsNone()`**

_No docstring._

</details>

#### class `TestDatabase`

Bases: `unittest.TestCase`

<details>
<summary>Methods (2)</summary>

**`setUp()`**

_No docstring._

**`init_database()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_DumpImportValidation`

#### class `TestDumpImportValidation`

Bases: `unittest.TestCase`

<details>
<summary>Methods (24)</summary>

**`setUp()`**

_No docstring._

**`test_splitRealisticDump()`**

_No docstring._

**`test_ignoredStatements()`**

_No docstring._

**`test_parseSimpleInsert()`**

_No docstring._

**`test_parseNullAndNumbers()`**

_No docstring._

**`test_parseEscapedQuotes()`**

_No docstring._

**`test_parseBackslashSequences()`**

_No docstring._

**`test_parseDatetimeAndEmoji()`**

_No docstring._

**`test_injectionPayloadInsideLiteralStaysData()`**

_No docstring._

**`test_parseMetaTableInsert()`**

_No docstring._

**`test_rejectSubquery()`**

_No docstring._

**`test_rejectFunctionCall()`**

_No docstring._

**`test_rejectOnDuplicateKeyTail()`**

_No docstring._

**`test_rejectStackedStatement()`**

_No docstring._

**`test_rejectComments()`**

_No docstring._

**`test_rejectUnknownTable()`**

_No docstring._

**`test_rejectUnknownColumn()`**

_No docstring._

**`test_rejectDuplicateColumn()`**

_No docstring._

**`test_rejectColumnValueCountMismatch()`**

_No docstring._

**`test_rejectMissingLeadingDatabaseId()`**

_No docstring._

**`test_rejectMalformedValues()`**

_No docstring._

**`test_safeIdentifierAccepted()`**

_No docstring._

**`test_unsafeIdentifierRejected()`**

_No docstring._

**`test_unescapeRoundtrip()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_ErrorMessages`

#### class `TestClassifyConnectionError`

Bases: `unittest.TestCase`

<details>
<summary>Methods (7)</summary>

**`test_access_denied_is_reported_as_credentials()`**

_No docstring._

**`test_unknown_database_is_reported_as_database_name()`**

_No docstring._

**`test_unreachable_server_is_reported_as_host()`**

_No docstring._

**`test_timeout_is_reported_separately()`**

_No docstring._

**`test_unrecognized_error_falls_back_to_generic_message()`**

_No docstring._

**`test_no_connection_detail_survives_classification()`**

_No docstring._

**`test_classification_is_case_insensitive()`**

_No docstring._

</details>

#### class `TestUserFacingError`

Bases: `unittest.TestCase`

<details>
<summary>Methods (3)</summary>

**`test_names_the_action_and_points_at_the_log()`**

_No docstring._

**`test_hint_is_appended()`**

_No docstring._

**`test_exception_text_is_never_part_of_the_message()`**

_No docstring._

</details>

#### class `TestClassifyFetchError`

Bases: `unittest.TestCase`

<details>
<summary>Methods (9)</summary>

**`test_none_stays_none()`**

_No docstring._

**`test_timeout()`**

_No docstring._

**`test_dns_failure()`**

_No docstring._

**`test_connection_refused()`**

_No docstring._

**`test_http_status_is_kept()`**

_No docstring._

**`test_parse_failure()`**

_No docstring._

**`test_size_limit()`**

_No docstring._

**`test_unknown_falls_back_to_error()`**

_No docstring._

**`test_no_url_or_host_survives_classification()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_FilamentDatabaseService`

#### class `FakeResponse`

<details>
<summary>Methods (2)</summary>

**`raise_for_status()`**

_No docstring._

**`iter_content(chunk_size)`**

_No docstring._

</details>

#### class `FakeSession`

<details>
<summary>Methods (1)</summary>

**`get(url, **kwargs)`**

_No docstring._

</details>

#### class `FilamentDatabaseServiceTest`

Bases: `unittest.TestCase`

<details>
<summary>Methods (10)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_status_uses_requested_ttl_for_next_refresh()`**

_No docstring._

**`test_retry_on_transient_network_error_then_success()`**

_No docstring._

**`test_build_index_deduplicates_ranges_and_marks_conflicts_ambiguous()`**

_No docstring._

**`test_fetch_writes_cache_and_reuses_it_before_refresh_slot()`**

_No docstring._

**`test_build_index_keeps_unique_document_links_and_discards_conflicts()`**

_No docstring._

**`test_build_index_infers_color_name_and_finish_from_product_name()`**

_No docstring._

**`test_build_index_preserves_up_to_three_structured_colors()`**

_No docstring._

**`test_build_index_identifies_tinted_and_untinted_transparent_products()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_FilamentTagParsers`

#### class `TestBinaryHelpers`

Bases: `unittest.TestCase`

<details>
<summary>Methods (3)</summary>

**`test_reads_within_range()`**

_No docstring._

**`test_out_of_range_returns_none_instead_of_raising()`**

_No docstring._

**`test_string_stops_at_null()`**

_No docstring._

</details>

#### class `TestGenericFilament`

Bases: `unittest.TestCase`

<details>
<summary>Methods (4)</summary>

**`test_cf_modifier_folds_into_type()`**

_No docstring._

**`test_unknown_material_is_kept_not_rejected()`**

_No docstring._

**`test_rgba_conversion_moves_alpha_to_the_end()`**

_No docstring._

**`test_unique_id_is_stable_and_ignores_argument_types()`**

_No docstring._

</details>

#### class `TestTagTypeMapping`

Bases: `unittest.TestCase`

<details>
<summary>Methods (1)</summary>

**`test_octoscale_strings()`**

_No docstring._

</details>

#### class `TestNdefParsing`

Bases: `unittest.TestCase`

<details>
<summary>Methods (4)</summary>

**`test_finds_mime_record_after_page_zero_header()`**

_No docstring._

**`test_uri_record_prefix_is_expanded()`**

_No docstring._

**`test_tag_without_capability_container_is_rejected()`**

_No docstring._

**`test_empty_and_garbage_input_do_not_raise()`**

_No docstring._

</details>

#### class `TestOpenSpoolParser`

Bases: `unittest.TestCase`

<details>
<summary>Methods (23)</summary>

**`buildTag(**overrides)`**

_No docstring._

**`test_parses_a_well_formed_tag()`**

_No docstring._

**`test_eight_digit_color_hex_keeps_only_the_first_six_as_rgb()`**

_No docstring._

**`test_eight_digit_color_hex_with_hash_prefix()`**

_No docstring._

**`test_defaults_apply_when_fields_are_absent()`**

_No docstring._

**`test_bed_temperature_from_the_tag_wins_over_the_material_table()`**

_No docstring._

**`test_bed_min_temp_alone_is_used()`**

_No docstring._

**`test_material_table_fills_in_when_the_tag_carries_no_bed_temperature()`**

_No docstring._

**`test_sentinel_bed_temperature_falls_back_to_the_table()`**

_No docstring._

**`test_bed_range_reaches_the_spool_fields()`**

_No docstring._

**`test_one_bed_value_still_fills_both_ends()`**

_No docstring._

**`test_foreign_protocol_is_rejected()`**

_No docstring._

**`test_inverted_temperature_range_is_rejected()`**

_No docstring._

**`test_wrong_tag_type_returns_none_rather_than_raising()`**

_No docstring._

**`test_truncated_tag_does_not_raise()`**

_No docstring._

**`test_additional_color_hexes_are_read()`**

_No docstring._

**`test_single_color_tag_keeps_its_unique_id()`**

_No docstring._

**`test_at_most_four_additional_colors_are_read()`**

_No docstring._

**`test_invalid_additional_entries_are_skipped_not_read_as_white()`**

_No docstring._

**`test_only_the_first_four_entries_count_even_if_invalid()`**

_No docstring._

**`test_additional_color_hexes_that_is_not_a_list_is_ignored()`**

_No docstring._

**`test_additional_color_with_hash_prefix()`**

_No docstring._

**`test_additional_colors_share_the_tags_alpha()`**

_No docstring._

</details>

#### class `TestSpoolEaseParser`

Bases: `unittest.TestCase`

<details>
<summary>Methods (8)</summary>

**`buildTag(query='M=PLA&B=SpoolEase&CC=FF0000&NN=200&NX=220&WL=750')`**

_No docstring._

**`test_parses_a_well_formed_tag()`**

_No docstring._

**`test_material_alias_is_resolved()`**

_No docstring._

**`test_multi_color_field_is_split()`**

_No docstring._

**`test_rgba_alpha_is_taken_from_an_eight_digit_value()`**

_No docstring._

**`test_missing_required_temperature_is_rejected()`**

_No docstring._

**`test_foreign_host_is_rejected()`**

_No docstring._

**`test_truncated_tag_does_not_raise()`**

_No docstring._

</details>

#### class `TestAnycubicParser`

Bases: `unittest.TestCase`

<details>
<summary>Methods (6)</summary>

**`test_parses_a_well_formed_tag()`**

_No docstring._

**`test_length_resolves_to_a_spool_weight()`**

_No docstring._

**`test_unknown_length_falls_back_to_one_kilo()`**

_No docstring._

**`test_cf_suffix_folds_into_the_type_name()`**

_No docstring._

**`test_missing_magic_is_rejected()`**

_No docstring._

**`test_truncated_tag_does_not_raise()`**

_No docstring._

</details>

#### class `TestElegooParser`

Bases: `unittest.TestCase`

<details>
<summary>Methods (6)</summary>

**`test_parses_a_well_formed_tag()`**

_No docstring._

**`test_digit_modifier_folds_into_the_type_name()`**

_No docstring._

**`test_cf_modifier_folds_via_generic_filament()`**

_No docstring._

**`test_unknown_material_pair_is_rejected()`**

_No docstring._

**`test_missing_magic_is_rejected()`**

_No docstring._

**`test_truncated_tag_does_not_raise()`**

_No docstring._

</details>

#### class `TestParsersRejectEachOthersTags`

Bases: `unittest.TestCase`

Every parser must reject every other vendor's tag - that is what makes the
first-match-wins dispatch safe.

<details>
<summary>Methods (2)</summary>

**`buildOpenSpoolTag()`**

_No docstring._

**`test_each_tag_is_claimed_by_exactly_one_parser()`**

_No docstring._

</details>

#### class `TestDispatch`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`test_picks_the_parser_that_recognizes_the_tag()`**

_No docstring._

**`test_unrecognized_tag_reports_which_parsers_were_tried()`**

_No docstring._

**`test_a_raising_parser_does_not_abort_the_dispatch()`**

_No docstring._

**`test_classic_tag_does_not_reach_ultralight_parsers()`**

_No docstring._

**`test_qidi_runs_after_the_keyed_classic_parsers()`**

_No docstring._

</details>

#### class `TestParserRegistry`

Bases: `unittest.TestCase`

<details>
<summary>Methods (6)</summary>

**`test_every_entry_is_complete()`**

_No docstring._

**`test_lookup_of_unknown_id()`**

_No docstring._

**`test_every_keyed_parser_names_its_key_and_stays_off_without_it()`**

_No docstring._

**`test_keyless_parsers_take_no_constructor_argument()`**

_No docstring._

**`test_no_parser_asks_for_key_b_without_needing_it()`**

_No docstring._

**`test_ultralight_parsers_do_not_request_sectors()`**

_No docstring._

</details>

#### class `TestSnapmakerTagParser`

Bases: `unittest.TestCase`

<details>
<summary>Methods (14)</summary>

**`setUp()`**

_No docstring._

**`test_parses_a_valid_tag()`**

_No docstring._

**`test_drying_time_is_hours_not_minutes()`**

_No docstring._

**`test_alpha_is_inverted()`**

_No docstring._

**`test_reads_multiple_colours()`**

_No docstring._

**`test_rejects_blank_and_implausible_tags()`**

_No docstring._

**`test_reads_the_main_types_completed_from_snapmakers_decoder()`**

_No docstring._

**`test_reads_the_sub_types_completed_from_snapmakers_decoder()`**

_No docstring._

**`test_an_unknown_sub_type_only_drops_the_modifier()`**

_No docstring._

**`test_peba_and_tpe_are_recognized_materials()`**

_No docstring._

**`test_every_snapmaker_main_type_is_a_known_base_material()`**

_No docstring._

**`test_rejects_wrong_tag_class()`**

_No docstring._

**`test_derives_sixteen_distinct_per_sector_keys()`**

_No docstring._

**`test_keys_depend_on_the_tag_uid()`**

_No docstring._

</details>

#### class `TestQidiTagParser`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`setUp()`**

_No docstring._

**`test_parses_a_valid_tag()`**

_No docstring._

**`test_rejects_a_blank_tag()`**

_No docstring._

**`test_rejects_implausible_temperatures()`**

_No docstring._

**`test_rejects_truncated_input()`**

_No docstring._

</details>

#### class `TestSnapmakerRealTagFields`

Bases: `unittest.TestCase`

Fields verified against a physical Snapmaker spool.

<details>
<summary>Methods (5)</summary>

**`setUp()`**

_No docstring._

**`test_keeps_the_rebadged_producer()`**

_No docstring._

**`test_producer_equal_to_vendor_is_not_duplicated()`**

_No docstring._

**`test_manufacturing_date_becomes_iso()`**

_No docstring._

**`test_missing_date_falls_back_to_the_sentinel()`**

_No docstring._

</details>

#### class `TestTigerTagParser`

Bases: `unittest.TestCase`

<details>
<summary>Methods (44)</summary>

**`setUp()`**

_No docstring._

**`test_alpha_below_255_is_transparent()`**

_No docstring._

**`test_alpha_255_is_opaque()`**

_No docstring._

**`test_rainbow_over_three_black_colours_is_spoolmanagers_rainbow()`**

_No docstring._

**`test_rainbow_stands_alone_without_transparency()`**

_No docstring._

**`test_a_rainbow_that_names_its_colours_keeps_them()`**

_No docstring._

**`test_reads_transparent_and_rainbow_frames_written_by_the_firmware()`**

_No docstring._

**`test_reads_colours_two_and_three()`**

_No docstring._

**`test_a_black_second_colour_needs_the_colour_count_aspect()`**

_No docstring._

**`test_rainbow_states_three_colours()`**

_No docstring._

**`test_aspect_two_is_asked_first_like_the_sdk()`**

_No docstring._

**`test_a_single_colour_aspect_two_falls_back_to_aspect_one()`**

_No docstring._

**`test_a_black_third_colour_with_tricolor()`**

_No docstring._

**`test_a_third_colour_alone_makes_the_second_black()`**

_No docstring._

**`test_the_colour_count_may_be_the_first_aspect()`**

_No docstring._

**`test_the_finish_stays_in_the_first_aspect()`**

_No docstring._

**`test_reads_td()`**

_No docstring._

**`test_a_single_colour_keeps_its_product_id()`**

_No docstring._

**`test_reads_a_three_colour_frame_written_by_the_octoscale_firmware()`**

_No docstring._

**`test_reads_the_remaining_amount()`**

_No docstring._

**`test_zero_remaining_is_not_set()`**

_No docstring._

**`test_remaining_above_the_nominal_amount_is_not_taken()`**

_No docstring._

**`test_remaining_uses_the_same_unit_as_the_nominal_amount()`**

_No docstring._

**`test_remaining_without_a_nominal_amount_is_kept()`**

_No docstring._

**`test_reads_the_message_as_display_name()`**

_No docstring._

**`test_empty_message_is_no_display_name()`**

_No docstring._

**`test_a_full_28_byte_message_needs_no_terminator()`**

_No docstring._

**`test_half_a_character_at_the_end_is_dropped()`**

_No docstring._

**`test_invalid_bytes_inside_the_message_are_replaced()`**

_No docstring._

**`test_remaining_and_message_do_not_change_the_product_id()`**

_No docstring._

**`test_reads_a_frame_written_by_the_octoscale_firmware()`**

_No docstring._

**`test_parses_a_valid_tag()`**

_No docstring._

**`test_bed_min_and_max_are_kept_separate_not_collapsed()`**

_No docstring._

**`test_bed_min_equal_to_max_still_reports_both()`**

_No docstring._

**`test_offsets_are_relative_to_user_memory()`**

_No docstring._

**`test_weight_unit_is_honoured()`**

_No docstring._

**`test_length_unit_leaves_the_weight_unset()`**

_No docstring._

**`test_rejects_foreign_and_blank_tags()`**

_No docstring._

**`test_rejects_truncated_and_implausible_input()`**

_No docstring._

**`test_unknown_material_id_degrades_instead_of_failing()`**

_No docstring._

**`test_aspect_comes_back_as_the_spools_finish()`**

_No docstring._

**`test_aspect_and_filament_type_are_not_a_material_characteristic()`**

_No docstring._

**`test_a_type_other_than_filament_stays_visible()`**

_No docstring._

**`test_every_predefined_finish_survives_a_round_trip()`**

_No docstring._

</details>

#### class `TestBambuTagParser`

Bases: `unittest.TestCase`

<details>
<summary>Methods (7)</summary>

**`setUp()`**

_No docstring._

**`test_disables_itself_without_a_key()`**

_No docstring._

**`test_parses_a_valid_tag()`**

_No docstring._

**`test_diameter_is_read_as_a_double()`**

_No docstring._

**`test_drying_time_stays_in_hours()`**

_No docstring._

**`test_derives_sixteen_per_sector_keys()`**

_No docstring._

**`test_rejects_implausible_content()`**

_No docstring._

</details>

#### class `TestOctoScaleExtendedTagParser`

Bases: `unittest.TestCase`

<details>
<summary>Methods (19)</summary>

**`setUp()`**

_No docstring._

**`test_parses_a_valid_v3_tag_with_every_field()`**

_No docstring._

**`test_v1_tag_has_no_v3_fields()`**

_No docstring._

**`test_v2_tag_has_bed_range_but_no_v3_fields()`**

_No docstring._

**`test_crc_mismatch_is_rejected()`**

_No docstring._

**`test_v3_tag_with_only_v2_crc_coverage_is_rejected()`**

_No docstring._

**`test_rejects_a_blank_tag()`**

_No docstring._

**`test_rejects_an_unknown_future_version()`**

_No docstring._

**`test_rejects_truncated_input()`**

_No docstring._

**`test_rejects_wrong_magic()`**

_No docstring._

**`test_sentinels_read_as_none_not_65535()`**

_No docstring._

**`test_minute_of_day_above_1439_reads_as_not_set()`**

_No docstring._

**`test_minute_of_day_zero_is_midnight_not_an_error()`**

_No docstring._

**`test_negative_offset_bytes_are_signed()`**

_No docstring._

**`test_strings_after_empty_slots_are_not_dropped()`**

_No docstring._

**`test_color_all_zero_below_v4_gate_is_ambiguous()`**

_No docstring._

**`test_color_all_zero_at_or_above_v4_gate_is_black()`**

_No docstring._

**`test_buffer2_ignored_without_block36_marker_even_with_plausible_bytes()`**

_No docstring._

**`test_buffer1_ignored_without_flag_bit()`**

_No docstring._

</details>

#### class `TestOctoScaleExtendedNtagTagParser`

Bases: `unittest.TestCase`

<details>
<summary>Methods (9)</summary>

**`setUp()`**

_No docstring._

**`test_parses_the_real_dump_with_every_verified_field()`**

_No docstring._

**`test_crc_mismatch_over_the_fixed_36_bytes_is_rejected()`**

_No docstring._

**`test_used_length_splits_correctly_across_the_page_boundary()`**

_No docstring._

**`test_all_eight_string_slots_are_read_past_empty_ones()`**

_No docstring._

**`test_page4_byte3_flags_are_ignored_not_read_as_strings_present()`**

_No docstring._

**`test_our_own_tag_is_claimed_before_openspool_despite_leftover_ndef_garbage()`**

_No docstring._

**`test_marker_position_is_scanned_not_hardcoded()`**

_No docstring._

**`test_rejects_a_blank_tag()`**

_No docstring._

</details>

#### class `TestOctoScaleExtendedNfcvTagParser`

Bases: `unittest.TestCase`

<details>
<summary>Methods (7)</summary>

**`setUp()`**

_No docstring._

**`test_parses_the_written_tag_fields()`**

_No docstring._

**`test_fields_this_carrier_structurally_lacks_are_absent_not_sentinels()`**

_No docstring._

**`test_rejects_an_empty_tag_with_the_real_leftover_ndef_bytes()`**

_No docstring._

**`test_rejects_an_unknown_version()`**

_No docstring._

**`test_rejects_wrong_magic()`**

_No docstring._

**`test_strings_absent_when_flag_bit_clear()`**

_No docstring._

</details>

#### class `TestOctoScaleExtendedClassicSectorCoverage`

Bases: `unittest.TestCase`

Two related bugs caught live on hardware (a real Mifare Classic tag):

1. The registered sector list must cover every block the parser reads - an earlier
   version named [2,3,4,5,6,7,8,9] (confusing *block* numbers 8,9,10,16 with *sector*
   numbers), which happened to still cover every needed block by luck, but:

2. Sector 0 MUST be requested even though this format writes nothing there. The
   firmware's /nfcreadstart returns only the requested sectors, concatenated with NO
   padding for the ones skipped - a sector list starting at 1 (not 0) makes the
   response begin at block 4, shifting every absolute offset this parser uses by 64
   bytes. The read itself succeeded (all sectors authenticated, legacy id "110"
   readable at byte 0 of the *response*), but parseTag() rejected the shifted data on
   a magic mismatch it never should have hit. The *reported* API error
   ("authentication failed") was a red herring from Qidi, which runs after this parser
   in the same dispatch loop and overwrites the shared lastError on its own unrelated
   rejection - a trap for future debugging of this dispatch, not just this bug.

Every fixture above this class builds a full 1024-byte image with real offsets
already correct, so none of them could catch either bug - they never simulate what
the firmware actually sends back for a sector-scoped read.

<details>
<summary>Methods (5)</summary>

**`test_sector_zero_is_registered()`**

_No docstring._

**`test_registered_sectors_cover_every_block_the_parser_reads()`**

_No docstring._

**`test_parses_the_real_sector_scoped_read_response()`**

_No docstring._

**`test_a_sector_list_missing_sector_zero_shifts_offsets_and_is_rejected()`**

_No docstring._

**`test_parses_when_only_the_registered_sectors_are_populated_and_padded()`**

_No docstring._

</details>

#### class `TestOctoScaleExtendedCrossCarrier`

Bases: `unittest.TestCase`

Registry-level guarantees that must hold across all three carriers together.

<details>
<summary>Methods (5)</summary>

**`test_classic_runs_before_qidi_but_after_keyed_parsers()`**

_No docstring._

**`test_ntag_extended_runs_before_every_ndef_parser()`**

_No docstring._

**`test_nfcv_registry_entry_requests_no_sectors()`**

_No docstring._

**`test_classic_and_nfcv_share_magic_but_not_position()`**

_No docstring._

**`test_each_carrier_rejects_the_others_fixture()`**

_No docstring._

</details>

#### class `TestOctoscaleColorFlagsHelpers`

Bases: `unittest.TestCase`

Direct tests of the shared flags-byte/color-grammar helpers used by all three v4/
v3/v2 extended parsers, independent of any single carrier's byte layout.

<details>
<summary>Methods (8)</summary>

**`test_parses_all_flag_bits()`**

_No docstring._

**`test_zero_flags_means_no_color_information()`**

_No docstring._

**`test_none_flags_treated_same_as_zero()`**

_No docstring._

**`test_compose_rainbow_ignores_everything_else()`**

_No docstring._

**`test_compose_transparent_with_three_colors()`**

_No docstring._

**`test_compose_untinted_transparent_with_no_colors()`**

_No docstring._

**`test_compose_opaque_single_color_no_prefix()`**

_No docstring._

**`test_compose_nothing_returns_none()`**

_No docstring._

</details>

#### class `TestOctoScaleExtendedClassicMultiColorV4`

Bases: `unittest.TestCase`

<details>
<summary>Methods (7)</summary>

**`setUp()`**

_No docstring._

**`test_three_transparent_colors_round_trip()`**

_No docstring._

**`test_two_opaque_colors_round_trip()`**

_No docstring._

**`test_rainbow_flag_produces_rainbow_string_regardless_of_rgb_bytes()`**

_No docstring._

**`test_v3_tag_composes_a_single_color_not_a_guessed_multi_color()`**

_No docstring._

**`test_v4_crc_uses_the_extended_56_byte_coverage()`**

_No docstring._

**`test_unknown_version_six_is_rejected()`**

_No docstring._

</details>

#### class `TestOctoScaleExtendedNtagMultiColorV2`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`setUp()`**

_No docstring._

**`test_three_transparent_colors_round_trip()`**

_No docstring._

**`test_string_buffer_starts_at_page_21_on_v2_not_19()`**

_No docstring._

**`test_v1_tag_still_reads_strings_from_page_19()`**

_No docstring._

**`test_unknown_version_four_is_rejected()`**

_No docstring._

</details>

#### class `TestOctoScaleExtendedNfcvMultiColorV3`

Bases: `unittest.TestCase`

<details>
<summary>Methods (6)</summary>

**`setUp()`**

_No docstring._

**`test_primary_color_is_now_read_on_a_plain_v2_tag()`**

_No docstring._

**`test_three_transparent_colors_round_trip_on_v3()`**

_No docstring._

**`test_v2_tag_composes_a_single_color_not_a_guessed_multi_color()`**

_No docstring._

**`test_unknown_version_five_is_rejected()`**

_No docstring._

**`test_version_one_is_rejected_minimum_is_two()`**

_No docstring._

</details>

#### class `TestOpenSpoolNfcvParser`

Bases: `unittest.TestCase`

nfcvOpenSpool: same NDEF/JSON format as NTAG OpenSpool, different carrier framing
(CC at block 0, NDEF at block 1 - see buildNfcvDump). The payload parsing itself is
shared with OpenSpoolTagParser (inheritance), so these tests only cover what differs:
carrier acceptance/rejection and that the shared TLV scan finds the NFC-V framing.

<details>
<summary>Methods (8)</summary>

**`buildTag(**overrides)`**

_No docstring._

**`test_parses_a_well_formed_nfcv_tag()`**

_No docstring._

**`test_wrong_tag_type_returns_none()`**

_No docstring._

**`test_ntag_parser_rejects_nfcv_scan()`**

_No docstring._

**`test_blank_tag_is_rejected()`**

_No docstring._

**`test_registered_under_the_nfcv_tag_class()`**

_No docstring._

**`test_bed_range_is_read()`**

_No docstring._

**`test_additional_color_hexes_are_read()`**

_No docstring._

</details>

#### class `TestOpenPrintTagParser`

Bases: `unittest.TestCase`

openPrintTag (NFC-V only): CBOR-in-NDEF, see common/OpenPrintTag.py for the format
and FilamentTagParsers.OpenPrintTagParser for the read side. Round-trips through the
real encoder (OpenPrintTagModule.buildTagPayload) rather than hand-built CBOR bytes,
so these tests exercise the same code path a real write would produce.

<details>
<summary>Methods (9)</summary>

**`buildTag(spoolModel=None)`**

_No docstring._

**`test_parses_a_well_formed_tag_round_tripped_through_the_real_encoder()`**

_No docstring._

**`test_material_type_enum_round_trips_through_the_index_not_just_free_text()`**

_No docstring._

**`test_unmapped_fields_are_absent_not_guessed()`**

_No docstring._

**`test_wrong_tag_type_returns_none()`**

_No docstring._

**`test_blank_tag_is_rejected()`**

_No docstring._

**`test_octoscale_extended_magic_is_not_misread_as_cbor()`**

_No docstring._

**`test_truncated_tag_does_not_raise()`**

_No docstring._

**`test_registered_under_the_nfcv_tag_class()`**

_No docstring._

</details>

#### class `TestOpenPrintTagCBORCodec`

Bases: `unittest.TestCase`

Direct tests of OpenPrintTag.py's decodeCBOR/decodePayload, independent of the
FilamentTagParsers dispatch - isolates codec bugs from parser/registry bugs.

<details>
<summary>Methods (5)</summary>

**`test_decodes_every_major_type_encodeCBOR_can_produce()`**

_No docstring._

**`test_float32_marker_decodes_to_a_plain_float()`**

_No docstring._

**`test_decode_payload_rejects_out_of_bounds_main_region()`**

_No docstring._

**`test_decode_main_region_skips_unknown_keys()`**

_No docstring._

**`test_drying_time_minutes_round_trips_to_hours()`**

_No docstring._

</details>

#### class `TestOctoScaleExtendedClassicDryingV5`

Bases: `unittest.TestCase`

v5 on Mifare Classic: dryingTemperature/dryingTime/td in block 17's free tail.

<details>
<summary>Methods (8)</summary>

**`setUp()`**

_No docstring._

**`test_all_three_fields_round_trip()`**

_No docstring._

**`test_drying_time_is_hours_not_minutes()`**

_No docstring._

**`test_sentinels_are_absent_not_zero()`**

_No docstring._

**`test_v4_tag_still_parses_without_the_new_fields()`**

_No docstring._

**`test_truncated_v5_tag_degrades_to_absent()`**

_No docstring._

**`test_v5_crc_coverage_is_unchanged_from_v4()`**

_No docstring._

**`test_td_rounding_covers_the_documented_range()`**

_No docstring._

</details>

#### class `TestOctoScaleExtendedNtagDryingV3`

Bases: `unittest.TestCase`

v3 on NTAG: drying/td at pages 21-22, string buffer pushed on to page 23.

<details>
<summary>Methods (7)</summary>

**`setUp()`**

_No docstring._

**`test_all_three_fields_round_trip()`**

_No docstring._

**`test_drying_time_is_hours_not_minutes()`**

_No docstring._

**`test_string_buffer_starts_at_page_23_on_v3()`**

_No docstring._

**`test_v2_tag_still_reads_strings_from_page_21()`**

_No docstring._

**`test_short_v3_read_is_rejected_rather_than_parsed_with_a_v2_string_start()`**

_No docstring._

**`test_sentinels_are_absent_not_zero()`**

_No docstring._

</details>

#### class `TestOctoScaleExtendedNfcvDryingV4`

Bases: `unittest.TestCase`

v4 on NFC-V: drying/td at blocks 26-27, after the v3 colors.

<details>
<summary>Methods (7)</summary>

**`setUp()`**

_No docstring._

**`test_all_three_fields_round_trip()`**

_No docstring._

**`test_drying_time_is_hours_not_minutes()`**

_No docstring._

**`test_strings_are_unaffected_by_the_new_fields()`**

_No docstring._

**`test_v3_tag_still_parses_without_the_new_fields()`**

_No docstring._

**`test_short_read_degrades_to_absent()`**

_No docstring._

**`test_sentinels_are_absent_not_zero()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (8)</summary>

**`buildNtagDump(ndefMessage)`**

A page-0 NTAG image carrying one NDEF message, as the firmware returns it.

**`buildMimeRecord(mimeType, payload)`**

Single short MIME record with MB+ME+SR set.

**`buildUriRecord(prefixCode, rest)`**

Single short well-known URI record.

**`ntagScan()`**

_No docstring._

**`buildNfcvDump(ndefMessage)`**

A block-0 NFC-V image carrying one NDEF message, as the firmware returns it.

Unlike NTAG (UID/lock bytes before a Page-3 CC), NFC-V has no such header: the CC
sits at block 0 itself and the NDEF TLV starts right at block 1 / byte offset 4 - per
RED FALCON (octoscale-46), confirmed against pn5180WriteNfcvOpenSpool. MLEN (byte 2)
is in 8-byte units on this carrier.

**`nfcvScan()`**

_No docstring._

**`buildAnycubicTag(sku='AC-PLA-001', brand='Anycubic', filamentType='PLA+ Silk', argb=(255, 17, 34, 51), minTemp=200, maxTemp=230, bedMaxTemp=60, diameterHundredths=175, lengthM=330)`**

Anycubic's binary layout, built from the offsets the parser reads.

**`buildElegooTag(materialId=0, modifierId=3, rgba=(17, 34, 51, 255), minTemp=190, maxTemp=220, diameterHundredths=175, weightGrams=1000)`**

Elegoo's binary layout, which lives at a fixed 0x40 offset into the page image.

</details>

### `octoprint_SpoolManagerExtended.test.test_FilamentTagToSpool`

#### class `FakeResponse`

<details>
<summary>Methods (1)</summary>

**`json()`**

_No docstring._

</details>

#### class `FakeOctoScale`

Stands in for SpoolManagerAPI._callOctoScale - records calls, replays answers.

#### class `TestFieldMapping`

Bases: `unittest.TestCase`

<details>
<summary>Methods (19)</summary>

**`test_maps_the_straightforward_fields()`**

_No docstring._

**`test_color_drops_alpha()`**

_No docstring._

**`test_multi_color_joins_and_caps_at_three()`**

_No docstring._

**`test_colour_flags_map_to_spoolmanagers_grammar()`**

_No docstring._

**`test_color_name_is_never_set()`**

_No docstring._

**`test_remaining_weight_is_never_derived_from_the_nominal_amount()`**

_No docstring._

**`test_a_remaining_amount_on_the_tag_goes_in_through_used_weight()`**

_No docstring._

**`test_a_full_spool_maps_to_zero_used()`**

_No docstring._

**`test_a_remaining_amount_without_a_usable_total_is_dropped()`**

_No docstring._

**`test_display_name_is_mapped_when_the_tag_has_one()`**

_No docstring._

**`test_temperature_prefers_max_then_min()`**

_No docstring._

**`test_zero_temperatures_are_dropped_not_stored()`**

_No docstring._

**`test_bed_temperature_mirrors_into_the_range()`**

_No docstring._

**`test_bed_range_is_preserved_when_the_tag_carries_one()`**

_No docstring._

**`test_drying_values_map_to_the_v12_fields()`**

_No docstring._

**`test_modifiers_go_to_material_characteristic_not_material()`**

_No docstring._

**`test_absent_values_produce_absent_keys()`**

_No docstring._

**`test_none_filament_maps_to_empty()`**

_No docstring._

**`test_diagnostics_keep_the_unique_id_out_of_the_spool_fields()`**

_No docstring._

</details>

#### class `TestOctoScaleTagReader`

Bases: `unittest.TestCase`

<details>
<summary>Methods (12)</summary>

**`buildReader(answers)`**

_No docstring._

**`test_successful_read_returns_the_bytes()`**

_No docstring._

**`test_byte_count_mismatch_is_refused()`**

_No docstring._

**`test_non_zero_start_page_is_refused()`**

_No docstring._

**`test_authentication_failure_is_not_retryable()`**

_No docstring._

**`test_tag_removed_is_retryable()`**

_No docstring._

**`test_busy_device_is_retryable()`**

_No docstring._

**`test_key_b_and_sectors_are_only_sent_when_given()`**

_No docstring._

**`test_sector_mask_is_forwarded()`**

_No docstring._

**`test_timeout_reports_retryable()`**

_No docstring._

**`test_probe_maps_the_tag_type()`**

_No docstring._

**`test_probe_without_a_tag_returns_none()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`filament(**overrides)`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_FirstStart`

Tests that the first start with a new local database logs no error.

A new SQLite file has no tables yet, so reading the scheme version fails with
"no such table"; that is the expected way to find out the tables must be created and
belongs in an info line, not in an ERROR with a traceback.

#### class `TestFirstStart`

Bases: `unittest.TestCase`

<details>
<summary>Methods (3)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_new_database_is_created_without_error()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_InventoryReport`

The inventory report of the spools tab: shared rows and the CSV, XLSX and PDF output.

#### class `FakeSettings`

<details>
<summary>Methods (1)</summary>

**`global_get(path, *args, **kwargs)`**

_No docstring._

</details>

#### class `FakeReportPlugin`

#### Functions

<details>
<summary>Functions (17)</summary>

**`spool(material='PLA', colorName='Red', vendor='Acme', used=250.0, total=1000.0, note=None)`**

_No docstring._

**`require_reportlab()`**

Skip where reportlab is missing or refuses this Python (it needs 3.10+).

**`database_settings(useExternal, host='db.example', name='spools')`**

_No docstring._

**`test_rows_without_notes()`**

_No docstring._

**`test_notes_column_appears_once_any_spool_has_notes()`**

_No docstring._

**`test_no_spools()`**

_No docstring._

**`test_context_for_the_internal_database()`**

_No docstring._

**`test_context_for_an_external_database()`**

_No docstring._

**`test_loopback_host_is_replaced_by_the_lan_address()`**

_No docstring._

**`test_loopback_host_stays_when_there_is_no_network()`**

_No docstring._

**`test_csv_report()`**

_No docstring._

**`test_xlsx_report()`**

_No docstring._

**`test_pdf_report(note)`**

_No docstring._

**`report_plugin()`**

_No docstring._

**`test_report_route(report_plugin, report_format, mimetype, extension, magic)`**

_No docstring._

**`test_report_route_lists_every_filtered_spool(report_plugin)`**

_No docstring._

**`test_report_route_rejects_other_formats(report_plugin)`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_JobUsageAcrossPauses`

#### class `FakeSettings`

<details>
<summary>Methods (1)</summary>

**`get(keys)`**

_No docstring._

</details>

#### class `FakeEventBus`

<details>
<summary>Methods (1)</summary>

**`fire(eventName, payload=None)`**

_No docstring._

</details>

#### class `FakeOdometer`

<details>
<summary>Methods (4)</summary>

**`extrude(toolIndex, length)`**

_No docstring._

**`getExtrusionAmount()`**

_No docstring._

**`reset_extruded_length()`**

_No docstring._

**`reset()`**

_No docstring._

</details>

#### class `NotOnMoonraker`

#### class `FakePlugin`

<details>
<summary>Methods (2)</summary>

**`loadSelectedSpools()`**

_No docstring._

**`events(eventName)`**

_No docstring._

</details>

#### class `TestReportCoversTheWholeJob`

Bases: `_JobTestCase`

<details>
<summary>Methods (7)</summary>

**`test_pauseThenEndReportsBothParts()`**

_No docstring._

**`test_failedEndAfterPauseReportsWhatThePauseBooked()`**

_No docstring._

**`test_everyPauseIsCounted()`**

_No docstring._

**`test_perToolEventsStillCarryEachPartAheadOfTheReport()`**

_No docstring._

**`test_newJobStartsFromZero()`**

_No docstring._

**`test_repeatedEndEventKeepsTheJobTotal()`**

_No docstring._

**`test_reportCanBeSerialized()`**

_No docstring._

</details>

#### class `TestSpoolChangeDuringTheJob`

Bases: `_JobTestCase`

<details>
<summary>Methods (4)</summary>

**`test_bothSpoolsAreListedAndSummed()`**

_No docstring._

**`test_spoolUsedAgainLaterIsListedOnceAndIsTheIdentity()`**

_No docstring._

**`test_weightIsUnknownWhenOneSpoolHasNoDensity()`**

_No docstring._

**`test_spoolInsertedAfterTheLastBookingIsNotCredited()`**

_No docstring._

</details>

#### class `TestToolsInTheReport`

Bases: `_JobTestCase`

<details>
<summary>Methods (5)</summary>

**`test_spoolsAreListedForASingleSpoolToo()`**

_No docstring._

**`test_toolWithoutSpoolAtTheEndStillReportsWhatItBooked()`**

_No docstring._

**`test_eachToolIndexOnceAndInPlace()`**

_No docstring._

**`test_idleToolKeepsItsSpoolWithZeroUsage()`**

_No docstring._

**`test_zeroBookingsDoNotMakeTheSourceMixed()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_LegacyMigration`

#### class `FakeSettings`

Stand-in for OctoPrint's settings: a data base folder plus the global plugin settings
tree, which is where the legacy namespace lives.

<details>
<summary>Methods (7)</summary>

**`getBaseFolder(name)`**

_No docstring._

**`global_get(path)`**

_No docstring._

**`get(keys)`**

_No docstring._

**`get_boolean(keys)`**

_No docstring._

**`set_boolean(keys, value)`**

_No docstring._

**`set(keys, value)`**

_No docstring._

**`save()`**

_No docstring._

</details>

#### class `FakeDatabaseManager`

<details>
<summary>Methods (1)</summary>

**`isSchemeUpgradeNeeded()`**

_No docstring._

</details>

#### class `FakePlugin`

Binds the real migration methods onto a lightweight stand-in - driving the full
SpoolmanagerPlugin would need OctoPrint's plugin loader.

<details>
<summary>Methods (2)</summary>

**`get_plugin_data_folder()`**

_No docstring._

**`get_settings_defaults()`**

_No docstring._

</details>

#### class `TestLegacyMigration`

Bases: `unittest.TestCase`

<details>
<summary>Methods (34)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_noLegacyInstallIsNotAvailable()`**

_No docstring._

**`test_legacyFolderWithOnlyCachesIsNotAvailable()`**

_No docstring._

**`test_legacyDatabaseMakesMigrationAvailable()`**

_No docstring._

**`test_legacySettingsAloneMakeMigrationAvailable()`**

_No docstring._

**`test_migrationCopiesAndKeepsTheOriginal()`**

_No docstring._

**`test_migrationAdoptsSettings()`**

_No docstring._

**`test_nothingToMigrateReportsFailure()`**

_No docstring._

**`test_populatedDatabaseCausesConflictAndChangesNothing()`**

_No docstring._

**`test_emptyDatabaseIsNotTreatedAsConflict()`**

_No docstring._

**`test_overwriteReplacesPopulatedDatabase()`**

_No docstring._

**`test_settingsOnlyMigrationIgnoresExistingDatabase()`**

_No docstring._

**`test_schemeUpgradeNeededIsReported()`**

_No docstring._

**`test_previewCountsSpoolsAndTemplatesSeparately()`**

_No docstring._

**`test_previewOfUnreadableFileReportsNotReadable()`**

_No docstring._

**`test_fileEntriesPreselectOnlyTheDatabase()`**

_No docstring._

**`test_fileNamesRestrictWhatIsCopied()`**

_No docstring._

**`test_fileNamesNoneCopiesEverything()`**

_No docstring._

**`test_includeSettingsFalseLeavesSettingsAlone()`**

_No docstring._

**`test_comparisonFallsBackToDefaultWhenNothingStored()`**

_No docstring._

**`test_comparisonMarksEqualValuesAsUnchanged()`**

_No docstring._

**`test_comparisonExcludesNonMigratableKeys()`**

_No docstring._

**`test_applyWritesOnlyTheNamedKeys()`**

_No docstring._

**`test_comparisonIncludesKeysTheLegacyPluginNeverStored()`**

_No docstring._

**`test_comparisonSkipsKeysNeitherSideHasAValueFor()`**

_No docstring._

**`test_applyWorksForAKeyTheLegacyPluginNeverStored()`**

_No docstring._

**`test_undoRestoresReplacedFileAndSettings()`**

_No docstring._

**`test_undoRemovesSettingsThatHadNoValueBefore()`**

_No docstring._

**`test_theTwoUndosAreIndependent()`**

_No docstring._

**`test_bannerRetiresAfterMigrationAndReturnsAfterUndo()`**

_No docstring._

**`test_dismissedHintStaysDismissed()`**

_No docstring._

**`test_undoWithoutRecordFailsCleanly()`**

_No docstring._

**`test_undoCannotRunTwice()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_LoadSpoolsByQueryValidation`

#### class `FakePlugin`

#### class `TestLoadSpoolsByQueryValidation`

Bases: `unittest.TestCase`

<details>
<summary>Methods (10)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_requestWithoutTableParametersIsRejected()`**

_No docstring._

**`test_sameRequestFailsInsideTheDatabaseLayer()`**

_No docstring._

**`test_emptyRequestNamesEveryMissingParameter()`**

_No docstring._

**`test_pagingMustBeANonNegativeInteger()`**

_No docstring._

**`test_materialFilterNeedsTheOtherFilters()`**

_No docstring._

**`test_sidebarQueryLoadsSpools()`**

_No docstring._

**`test_tableQueryLoadsSpools()`**

_No docstring._

**`test_pageSizeAllNeedsNoPaging()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_MoonrakerFilamentMetaData`

#### class `FakeU1RfidManager`

#### class `FakeFileManager`

<details>
<summary>Methods (2)</summary>

**`get_metadata(origin, path)`**

_No docstring._

**`path_on_disk(origin, path)`**

_No docstring._

</details>

#### class `FakePlugin`

Binds the real metadata resolution onto a stand-in - the full plugin needs OctoPrint's
loader to inject _printer/_file_manager.

#### class `TestMoonrakerFilamentMetaData`

Bases: `unittest.TestCase`

<details>
<summary>Methods (12)</summary>

**`test_perToolUsageIsReadFromMoonraker()`**

_No docstring._

**`test_moonrakerWinsOverConnectorToolZeroMetadata()`**

_No docstring._

**`test_unusedToolsAreAbsentNotZero()`**

_No docstring._

**`test_multiToolJobKeepsEveryUsedTool()`**

_No docstring._

**`test_nonMoonrakerPrinterFallsBackToConnectorMetadata()`**

_No docstring._

**`test_localJobDoesNotQueryMoonraker()`**

_No docstring._

**`test_missingBreakdownFallsBackToConnectorMetadata()`**

_No docstring._

**`test_unreachableMoonrakerFallsBackToConnectorMetadata()`**

_No docstring._

**`test_scalarDiameterIsAccepted()`**

_No docstring._

**`test_lengthSurvivesUnusableDiameter()`**

_No docstring._

**`test_pathIsUrlEncoded()`**

_No docstring._

**`test_resliceInvalidatesCachedResult()`**

_No docstring._

</details>

#### class `PerLocationFileManager`

Bases: `FakeFileManager`

<details>
<summary>Methods (1)</summary>

**`get_metadata(origin, path)`**

_No docstring._

</details>

#### class `TestPrinterFileWithoutAnalysis`

Bases: `unittest.TestCase`

<details>
<summary>Methods (2)</summary>

**`test_noAnalysisYieldsNoUsage()`**

_No docstring._

**`test_laterCandidateWithAnalysisIsStillFound()`**

_No docstring._

</details>

#### class `FakeUploadAnalysis`

<details>
<summary>Methods (1)</summary>

**`filamentFor(path)`**

_No docstring._

</details>

#### class `TestPrinterFileAnalysedOnUpload`

Bases: `unittest.TestCase`

<details>
<summary>Methods (2)</summary>

**`test_usageCountedOnUploadIsUsed()`**

_No docstring._

**`test_localFilesDoNotAskTheUploadAnalysis()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_MoonrakerPrintUsage`

#### class `FakeSettings`

<details>
<summary>Methods (1)</summary>

**`get(keys)`**

_No docstring._

</details>

#### class `FakeEventBus`

<details>
<summary>Methods (1)</summary>

**`fire(eventName, payload=None)`**

_No docstring._

</details>

#### class `FakeOdometer`

<details>
<summary>Methods (2)</summary>

**`getExtrusionAmount()`**

_No docstring._

**`reset_extruded_length()`**

_No docstring._

</details>

#### class `FakeMoonraker`

#### class `FakePlugin`

<details>
<summary>Methods (2)</summary>

**`loadSelectedSpools()`**

_No docstring._

**`events(eventName)`**

_No docstring._

</details>

#### class `TestBookingWhatKlipperCounted`

Bases: `_BookingTestCase`

<details>
<summary>Methods (6)</summary>

**`test_canceledJobBooksWhatKlipperExtruded()`**

_No docstring._

**`test_failedJobBooksWhatKlipperExtruded()`**

_No docstring._

**`test_successfulJobBooksTheCountRatherThanTheSlicedPlan()`**

_No docstring._

**`test_jobOnSeveralToolsIsSplitBySlicedShares()`**

_No docstring._

**`test_jobClearedBeforeItsEndIsTakenFromItsStart()`**

_No docstring._

**`test_repeatedEndEventBooksTheCountOnce()`**

_No docstring._

</details>

#### class `TestWhenKlipperCountIsNotUsed`

Bases: `_BookingTestCase`

<details>
<summary>Methods (6)</summary>

**`test_countOfAnotherJobIsIgnored()`**

_No docstring._

**`test_countThatIsNotFinalIsIgnored()`**

_No docstring._

**`test_unreachableMoonrakerLeavesTheSlicedFallback()`**

_No docstring._

**`test_errorWhileReadingTheCountLeavesTheSlicedFallback()`**

_No docstring._

**`test_jobTheOdometerCountedKeepsTheOdometer()`**

_No docstring._

**`test_pauseAndMidPrintSpoolChangeDoNotAskMoonraker()`**

_No docstring._

</details>

#### class `TestLocalJobOnMoonraker`

Bases: `_BookingTestCase`

<details>
<summary>Methods (3)</summary>

**`test_successfulLocalJobBooksWhatKlipperCounted()`**

_No docstring._

**`test_canceledLocalJobBooksWhatKlipperExtruded()`**

_No docstring._

**`test_printerFileOfTheSameNameIsNotThisJob()`**

_No docstring._

</details>

#### class `TestToolWithoutSpool`

Bases: `_BookingTestCase`

<details>
<summary>Methods (6)</summary>

**`test_toolsTheJobDoesNotUseDoNotWarn()`**

_No docstring._

**`test_toolKlipperCountedForWarnsWithTheCount()`**

_No docstring._

**`test_toolTheJobIsSlicedForWarnsWithoutKlipper()`**

_No docstring._

**`test_extrudedFilamentWarnsWithTheOdometerValue()`**

_No docstring._

**`test_midPrintCommitWarnsOnlyForWhatWasExtruded()`**

_No docstring._

**`test_jobMetadataIsNotReadWhenEveryToolHasASpool()`**

_No docstring._

</details>

#### class `TestJobUsageReport`

Bases: `_BookingTestCase`

<details>
<summary>Methods (4)</summary>

**`test_reportCarriesTheSnapshotAndTheJob()`**

_No docstring._

**`test_reportIsSentAlsoWhenNothingWasBooked()`**

_No docstring._

**`test_reportIsACopy()`**

_No docstring._

**`test_noReportForPauseOrMidPrintSpoolChange()`**

_No docstring._

</details>

#### class `TestJobFilamentUsageApi`

Bases: `_BookingTestCase`

<details>
<summary>Methods (4)</summary>

**`test_usageByPhysicalToolsWithoutUnusedTools()`**

_No docstring._

**`test_usageForAnExplicitFile()`**

_No docstring._

**`test_resultIsACopy()`**

_No docstring._

**`test_noneWithoutJobOrMetadata()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_MqttManager`

#### class `FakeSettings`

<details>
<summary>Methods (5)</summary>

**`get(keys)`**

_No docstring._

**`get_boolean(keys)`**

_No docstring._

**`set(keys, value)`**

_No docstring._

**`save()`**

_No docstring._

**`global_get(path)`**

_No docstring._

</details>

#### class `FakeProfiles`

<details>
<summary>Methods (1)</summary>

**`get_current_or_default()`**

_No docstring._

</details>

#### class `FakeSpool`

#### class `FakePlugin`

<details>
<summary>Methods (1)</summary>

**`loadSelectedSpools()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (21)</summary>

**`clock()`**

_No docstring._

**`mqtt()`**

_No docstring._

**`make(mqtt, clock, tools=1, **settings)`**

_No docstring._

**`settle(manager, clock)`**

_No docstring._

**`states(mqtt, topic)`**

_No docstring._

**`test_topics_and_unique_ids_are_unchanged(mqtt, clock)`**

_No docstring._

**`test_without_the_instance_name_the_topics_stay_on_the_base(mqtt, clock)`**

_No docstring._

**`test_the_instance_name_is_stored_on_the_first_start(mqtt, clock, monkeypatch)`**

_No docstring._

**`test_fewer_tools_remove_their_entities(mqtt, clock)`**

_No docstring._

**`test_nothing_is_published_while_mqtt_is_off(mqtt, clock)`**

_No docstring._

**`test_a_selection_is_published_at_once(mqtt, clock)`**

_No docstring._

**`test_an_unchanged_state_is_not_sent_again(mqtt, clock)`**

_No docstring._

**`test_the_minimum_interval_sends_only_the_latest_value(mqtt, clock)`**

_No docstring._

**`test_a_state_the_broker_missed_goes_out_later(mqtt, clock)`**

_No docstring._

**`test_qos_and_retain_follow_the_settings(mqtt, clock)`**

_No docstring._

**`test_a_home_assistant_restart_republishes_the_states(mqtt, clock)`**

_No docstring._

**`test_a_new_instance_name_moves_the_topics(mqtt, clock)`**

_No docstring._

**`test_shutdown_marks_the_instance_offline(mqtt, clock)`**

_No docstring._

**`test_the_plugin_shuts_down_before_octoprint_mqtt()`**

_No docstring._

**`test_mqtt_settings_defaults()`**

_No docstring._

**`test_the_settings_template_includes_the_shared_tab()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_NoteSanitizer`

#### class `TestSanitizeNoteHtml`

Bases: `unittest.TestCase`

<details>
<summary>Methods (9)</summary>

**`test_the_editor_markup_is_kept()`**

_No docstring._

**`test_scripts_handlers_and_other_tags_go()`**

_No docstring._

**`test_unsafe_links_become_text()`**

_No docstring._

**`test_links_get_a_scheme_and_open_in_a_new_tab()`**

_No docstring._

**`test_only_editor_classes_colours_and_list_kinds_stay()`**

_No docstring._

**`test_attribute_breakouts_are_text()`**

_No docstring._

**`test_no_break_spaces_become_spaces()`**

_No docstring._

**`test_empty_values()`**

_No docstring._

**`test_normalize_link_url()`**

_No docstring._

</details>

#### class `TestNoteHtmlOnTheWay`

Bases: `unittest.TestCase`

<details>
<summary>Methods (3)</summary>

**`test_saving_cleans_the_note()`**

_No docstring._

**`test_a_stored_note_is_cleaned_for_the_browser()`**

_No docstring._

**`test_a_spool_without_note_html_keeps_none()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_NumericFieldValidation`

#### class `TestIntRangeValidation`

Bases: `unittest.TestCase`

<details>
<summary>Methods (8)</summary>

**`setUp()`**

_No docstring._

**`test_value_inside_the_range_is_accepted()`**

_No docstring._

**`test_value_exactly_at_the_maximum_is_accepted()`**

_No docstring._

**`test_value_above_the_maximum_is_reported()`**

_No docstring._

**`test_the_minutes_bug_value_is_rejected()`**

_No docstring._

**`test_without_a_maximum_nothing_is_capped()`**

_No docstring._

**`test_both_bounds_can_fail_independently()`**

_No docstring._

**`test_a_non_numeric_value_still_fails_as_before()`**

_No docstring._

</details>

#### class `TestFloatRangeValidation`

Bases: `unittest.TestCase`

<details>
<summary>Methods (4)</summary>

**`setUp()`**

_No docstring._

**`test_td_inside_its_defined_range_is_accepted()`**

_No docstring._

**`test_td_above_its_defined_range_is_reported()`**

_No docstring._

**`test_without_a_maximum_nothing_is_capped()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_OctoScaleFirmware`

#### class `TestParseVersionBody`

Bases: `unittest.TestCase`

<details>
<summary>Methods (8)</summary>

**`test_real_device_body()`**

_No docstring._

**`test_release_body_without_suffix()`**

_No docstring._

**`test_bare_version_without_prefix()`**

_No docstring._

**`test_surrounding_whitespace_and_newlines()`**

_No docstring._

**`test_empty_body_is_an_error()`**

_No docstring._

**`test_none_body_is_an_error()`**

_No docstring._

**`test_unreadable_body_is_an_error()`**

_No docstring._

**`test_error_message_is_truncated()`**

_No docstring._

</details>

#### class `TestCompareToMinimum`

Bases: `unittest.TestCase`

<details>
<summary>Methods (14)</summary>

**`test_exact_minimum_is_ok()`**

_No docstring._

**`test_minimum_with_dev_suffix_is_ok()`**

_No docstring._

**`test_minimum_with_rc_suffix_is_ok()`**

_No docstring._

**`test_newer_patch_is_ok()`**

_No docstring._

**`test_newer_minor_is_ok()`**

_No docstring._

**`test_newer_major_is_ok()`**

_No docstring._

**`test_double_digit_patch_compares_numerically()`**

_No docstring._

**`test_one_step_below_minimum_is_too_old()`**

_No docstring._

**`test_one_step_below_minimum_with_suffix_is_too_old()`**

_No docstring._

**`test_historic_release_is_too_old()`**

_No docstring._

**`test_much_older_is_too_old()`**

_No docstring._

**`test_unparseable_version_is_unknown_not_too_old()`**

_No docstring._

**`test_compare_tolerates_none()`**

_No docstring._

**`test_compare_tolerates_a_version_without_numbers()`**

_No docstring._

</details>

#### class `TestEvaluateVersionBody`

Bases: `unittest.TestCase`

<details>
<summary>Methods (4)</summary>

**`test_ok_carries_no_message()`**

_No docstring._

**`test_too_old_names_both_versions()`**

_No docstring._

**`test_unknown_has_no_version_but_keeps_required()`**

_No docstring._

**`test_unreachable_matches_the_parsed_shape()`**

_No docstring._

</details>

#### class `TestHostileInput`

Bases: `unittest.TestCase`

The body comes off the network, so a malformed one must stay cheap and harmless.

CodeQL alert 44: the original pattern used search(), which retries at every position.
A body of N digits with no match cost O(N^2) - 20k digits measured at 1.8s, 60k at
15.8s, blocking an OctoPrint request thread the whole time.

<details>
<summary>Methods (5)</summary>

**`test_long_digit_run_is_fast()`**

_No docstring._

**`test_long_suffix_is_fast()`**

_No docstring._

**`test_oversized_body_is_truncated_before_matching()`**

_No docstring._

**`test_error_message_never_echoes_the_whole_body()`**

_No docstring._

**`test_absurd_version_numbers_do_not_crash()`**

_No docstring._

</details>

#### class `TestFormatVersion`

Bases: `unittest.TestCase`

<details>
<summary>Methods (1)</summary>

**`test_minimum_display_matches_the_constant()`**

_No docstring._

</details>

#### class `TestMinimumIsTheReleasedRequirement`

Bases: `unittest.TestCase`

The one deliberately literal assertion about the minimum in this file.

Everything else derives the boundary from MINIMUM_FIRMWARE, which keeps a bump to the
one-line change OctoScaleFirmware.py promises - but it also means a bump in either
direction, including an accidental revert, passes the rest of the suite unnoticed.
The required firmware is a documented product requirement (README, release notes), so
changing it is a decision that has to be made twice: here and in the constant.

<details>
<summary>Methods (1)</summary>

**`test_minimum_is_0_0_6()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_OctoScaleFirmwareCache`

#### class `FakeOctoScaleHost`

Stands in for the plugin: same cache methods, a scripted _callOctoScale.

<details>
<summary>Methods (2)</summary>

**`invalidateOctoScaleFirmwareCache()`**

_No docstring._

**`getOctoScaleFirmwareVerdict(baseUrl, forceRecheck=False)`**

_No docstring._

</details>

#### class `TestFakeMatchesProduction`

Bases: `unittest.TestCase`

The methods above are copies, so they can silently drift from the real ones.

This compares them against the source of SpoolManagerAPI.py textually - crude, but it
is the only thing standing between "these tests pass" and "these tests still describe
the shipped code". If it fails, the copies above need updating, not deleting.

<details>
<summary>Methods (3)</summary>

**`test_copied_methods_still_exist_in_the_api()`**

_No docstring._

**`test_transport_errors_are_not_echoed_to_the_client()`**

CodeQL alerts 45/46: str(e) from requests carried the urllib3 chain - host,
port, OS error - into JSON the browser renders. The detail belongs in the log.

Checked against the source rather than by calling it, because the leak was in a
branch that only a dead socket reaches. If this fails, look at whether a new
`"... " + str(e)` was handed to a caller that returns it, not at this test.

**`test_reprobe_condition_still_matches()`**

_No docstring._

</details>

#### class `TestVerdictCaching`

Bases: `unittest.TestCase`

<details>
<summary>Methods (10)</summary>

**`test_first_call_probes()`**

_No docstring._

**`test_ok_verdict_is_reused()`**

_No docstring._

**`test_too_old_verdict_is_reused()`**

_No docstring._

**`test_unknown_verdict_is_reprobed()`**

_No docstring._

**`test_unreachable_never_reports_too_old()`**

_No docstring._

**`test_verdict_is_not_reused_for_a_different_address()`**

_No docstring._

**`test_force_recheck_probes_again()`**

_No docstring._

**`test_invalidate_forces_a_fresh_probe()`**

_No docstring._

**`test_cache_entry_records_the_address()`**

_No docstring._

**`test_cache_is_per_instance()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_OctoScaleUrl`

#### class `TestNormalizeOctoScaleUrl`

Bases: `unittest.TestCase`

<details>
<summary>Methods (12)</summary>

**`test_bare_ip_gets_http_scheme()`**

_No docstring._

**`test_hostname_gets_http_scheme()`**

_No docstring._

**`test_existing_http_scheme_is_kept()`**

_No docstring._

**`test_https_scheme_is_kept()`**

_No docstring._

**`test_trailing_slash_is_removed()`**

_No docstring._

**`test_multiple_trailing_slashes_are_removed()`**

_No docstring._

**`test_surrounding_whitespace_is_stripped()`**

_No docstring._

**`test_port_is_kept()`**

_No docstring._

**`test_none_stays_none()`**

_No docstring._

**`test_empty_string_becomes_none()`**

_No docstring._

**`test_whitespace_only_becomes_none()`**

_No docstring._

**`test_slash_only_becomes_none()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_OpenPrintTag`

#### class `SpoolStub`

#### class `TestCBOREncoder`

Bases: `unittest.TestCase`

<details>
<summary>Methods (13)</summary>

**`test_small_unsigned_integers()`**

_No docstring._

**`test_larger_unsigned_integers()`**

_No docstring._

**`test_negative_integers()`**

_No docstring._

**`test_floats_use_double_precision_by_default()`**

_No docstring._

**`test_float32_wrapper_encodes_binary32()`**

_No docstring._

**`test_simple_values()`**

_No docstring._

**`test_text_strings()`**

_No docstring._

**`test_text_strings_are_utf8()`**

_No docstring._

**`test_byte_strings()`**

_No docstring._

**`test_arrays()`**

_No docstring._

**`test_maps_with_integer_keys()`**

_No docstring._

**`test_map_key_order_is_deterministic()`**

_No docstring._

**`test_unsupported_type_raises()`**

_No docstring._

</details>

#### class `TestNDEFMessage`

Bases: `unittest.TestCase`

<details>
<summary>Methods (2)</summary>

**`test_short_record_header()`**

_No docstring._

**`test_long_record_uses_four_byte_length()`**

_No docstring._

</details>

#### class `TestColorEncoding`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`test_hash_prefixed_hex()`**

_No docstring._

**`test_hex_without_hash()`**

_No docstring._

**`test_shorthand_hex_is_expanded()`**

_No docstring._

**`test_alpha_is_discarded()`**

_No docstring._

**`test_unparsable_or_missing_color_is_none()`**

_No docstring._

</details>

#### class `TestMaterialTypeIndex`

Bases: `unittest.TestCase`

<details>
<summary>Methods (3)</summary>

**`test_known_abbreviations()`**

_No docstring._

**`test_no_fuzzy_matching()`**

_No docstring._

**`test_empty_or_missing()`**

_No docstring._

</details>

#### class `TestUtf8Truncation`

Bases: `unittest.TestCase`

<details>
<summary>Methods (3)</summary>

**`test_short_value_is_untouched()`**

_No docstring._

**`test_truncates_on_a_codepoint_boundary()`**

_No docstring._

**`test_none_passes_through()`**

_No docstring._

</details>

#### class `TestSpoolMapping`

Bases: `unittest.TestCase`

<details>
<summary>Methods (6)</summary>

**`test_maps_only_the_main_section()`**

_No docstring._

**`test_full_spool_produces_the_expected_key_set()`**

_No docstring._

**`test_material_type_omitted_on_no_match()`**

_No docstring._

**`test_color_omitted_when_unset()`**

_No docstring._

**`test_temperature_range_falls_back_to_target()`**

_No docstring._

**`test_explicit_temperature_range_is_kept()`**

_No docstring._

</details>

#### class `TestDryingAndTransmissionDistance`

Bases: `unittest.TestCase`

Spec keys 57/58/27, added with database scheme V12.

<details>
<summary>Methods (7)</summary>

**`test_absent_values_are_not_written()`**

_No docstring._

**`test_drying_time_is_converted_from_hours_to_minutes()`**

_No docstring._

**`test_drying_temperature_is_written_as_is()`**

_No docstring._

**`test_transmission_distance_keeps_its_fraction()`**

_No docstring._

**`test_zero_drying_time_stays_zero_rather_than_vanishing()`**

_No docstring._

**`test_all_three_keys_are_registered()`**

_No docstring._

**`test_they_are_no_longer_listed_as_unmapped()`**

_No docstring._

</details>

#### class `TestUnmappedFields`

Bases: `unittest.TestCase`

<details>
<summary>Methods (4)</summary>

**`test_unresolved_field_names_is_empty_for_a_normal_spool()`**

_No docstring._

**`test_dropped_field_names_lists_values_with_no_spec_key()`**

_No docstring._

**`test_dropped_field_names_empty_when_none_are_set()`**

_No docstring._

**`test_truncated_field_names()`**

_No docstring._

</details>

#### class `TestEncoding`

Bases: `unittest.TestCase`

<details>
<summary>Methods (6)</summary>

**`test_encoding_succeeds_for_a_full_spool()`**

_No docstring._

**`test_region_layout_is_meta_main_aux()`**

_No docstring._

**`test_section_size_limit_is_enforced()`**

_No docstring._

**`test_unknown_section_raises()`**

_No docstring._

**`test_build_tag_payload_end_to_end()`**

_No docstring._

**`test_golden_bytes_for_a_fully_populated_spool()`**

_No docstring._

</details>

#### class `TestWritePayloadDryingUnits`

Bases: `unittest.TestCase`

The payload sent to /nfcwritespool must speak the tag's units, not ours.

The firmware writes what it is given without converting, and every tag format that
carries drying time stores minutes (OpenPrintTag spec key 58). SpoolManager stores
hours - so 8 hours would reach the tag as 8 minutes without this conversion.

<details>
<summary>Methods (7)</summary>

**`buildPayload(**overrides)`**

_No docstring._

**`test_drying_time_is_sent_in_minutes()`**

_No docstring._

**`test_unset_drying_time_stays_none()`**

_No docstring._

**`test_zero_hours_is_sent_as_zero_minutes()`**

_No docstring._

**`test_drying_temperature_is_sent_unchanged()`**

_No docstring._

**`test_transmission_distance_is_sent_unchanged()`**

_No docstring._

**`test_write_payload_and_openprinttag_preview_agree()`**

_No docstring._

</details>

#### class `TestTagFormats`

Bases: `unittest.TestCase`

<details>
<summary>Methods (14)</summary>

**`test_spool_id_format_is_supported()`**

_No docstring._

**`test_openprinttag_nfcv_is_registered_and_supported()`**

_No docstring._

**`test_unknown_format_is_not_supported()`**

_No docstring._

**`test_spool_id_payload_contains_the_database_id()`**

_No docstring._

**`test_nfcv_format_setting_resolves_openprinttag()`**

_No docstring._

**`test_format_for_tag_type_nfcv_openprinttag()`**

_No docstring._

**`test_format_for_tag_type_unknown_setting_falls_back_to_extended()`**

_No docstring._

**`test_format_for_tag_type_openprinttag_only_applies_to_nfcv()`**

_No docstring._

**`test_ntag_format_setting_resolves_extended()`**

_No docstring._

**`test_format_for_tag_type_ntag_extended()`**

_No docstring._

**`test_format_for_tag_type_ntag_unknown_setting_falls_back_to_openspool()`**

_No docstring._

**`test_format_for_tag_type_ntag_extended_does_not_affect_nfcv()`**

_No docstring._

**`test_ntag_extended_is_registered_and_supported()`**

_No docstring._

**`test_resolve_temperature_range_falls_back_to_target()`**

_No docstring._

</details>

#### class `TestFieldsForJson`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`test_unwraps_float32_markers()`**

_No docstring._

**`test_result_is_json_serializable()`**

_No docstring._

**`test_leaves_the_original_untouched()`**

_No docstring._

**`test_renders_byte_values_as_hex()`**

_No docstring._

**`test_tolerates_a_non_dict_section()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_PauseByPrinterState`

#### class `FakePrinter`

<details>
<summary>Methods (2)</summary>

**`get_current_data()`**

_No docstring._

_property_ **`current_job()`**

_No docstring._

</details>

#### class `EventPlugin`

Bases: `FakePlugin`

#### class `TestPauseByPrinterState`

Bases: `_ProgressBookingTestCase`

<details>
<summary>Methods (11)</summary>

**`setUp()`**

_No docstring._

**`test_aResumeReportedAsStartKeepsTheJob()`**

_No docstring._

**`test_everyEventTwiceKeepsTheJob()`**

_No docstring._

**`test_aPrintStartedAtThePrinterIsNotItsOwnSuccessor()`**

_No docstring._

**`test_everyOtherStartIsANewJob()`**

_No docstring._

**`test_aStartWithAnotherFileWhilePausedIsANewJob()`**

_No docstring._

**`test_aCancelDuringAPauseBooksTheProgressOfThePause()`**

_No docstring._

**`test_aReportedCancelIsBookedOnce()`**

_No docstring._

**`test_aClockThatStartedAgainDoesNotHideTheJob()`**

_No docstring._

**`test_aShortJobIsStillTakenForAFalseAlarm()`**

_No docstring._

**`test_aPauseWithoutAJobBooksNothing()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_PlainGcodeFilamentMetaData`

#### class `FakePlugin`

Binds the parser straight off the production class, so these tests run against the
real implementation rather than a copy of it.

#### class `FakePrinterFile`

#### class `FakeConnection`

Printer storage as the bambu connector exposes it.

<details>
<summary>Methods (1)</summary>

**`get_printer_files(*args, **kwargs)`**

_No docstring._

</details>

#### class `TestPlainGcodeFilamentMetaData`

Bases: `unittest.TestCase`

<details>
<summary>Methods (15)</summary>

**`setUp()`**

_No docstring._

**`test_scalarUsageIsReadAsTool0()`**

_No docstring._

**`test_volumeIsConvertedFromCm3ToMm3()`**

_No docstring._

**`test_missingVolumeCommentStillYieldsLength()`**

_No docstring._

**`test_perToolUsageKeepsTheToolTheJobActuallyUses()`**

_No docstring._

**`test_unusedToolsAreAbsentRatherThanZero()`**

_No docstring._

**`test_gcodeWithoutFilamentCommentYieldsNone()`**

_No docstring._

**`test_allZeroUsageYieldsNone()`**

_No docstring._

**`test_unparsableValueYieldsNone()`**

_No docstring._

**`test_truncatedFileYieldsNoneInsteadOfRaising()`**

_No docstring._

**`test_binaryGarbageYieldsNoneInsteadOfRaising()`**

_No docstring._

**`test_readsFromAPathAsWellAsAStream()`**

_No docstring._

**`test_onlyTheTailIsRead()`**

_No docstring._

**`test_commentBeyondTheTailWindowIsNotFound()`**

_No docstring._

**`test_lastSummaryWinsWhenAFileCarriesTwo()`**

_No docstring._

</details>

#### class `TestPrinterFilePathResolution`

Bases: `unittest.TestCase`

The bambu connector reports a job path built from the printer's subtask_name with
".gcode.3mf" appended (connector.py _update_job_from_state()). For a job sent as
plain gcode that names a file which is not on the SD card: the printer holds
"bracket_PLA_8m6s.gcode", the job says "...gcode.3mf", and the download
fails. Observed on a Bambu instance.

<details>
<summary>Methods (7)</summary>

**`setUp()`**

_No docstring._

**`test_reportedPathIsCorrectedToTheFileOnStorage()`**

_No docstring._

**`test_existingPathIsLeftAlone()`**

_No docstring._

**`test_unknownPathIsLeftAloneWhenNoAlternativeExists()`**

_No docstring._

**`test_pathInSubfolderIsFound()`**

_No docstring._

**`test_unreachablePrinterLeavesPathUnchanged()`**

_No docstring._

**`test_emptyListingLeavesPathUnchanged()`**

_No docstring._

</details>

#### class `TestUnslicedProjectFileDetection`

Bases: `unittest.TestCase`

Bambu Studio / Orca leave the project file next to the sliced job on printer storage
("bracket.3mf" beside "bracket.gcode.3mf"). Both carry a
Metadata/slice_info.config, but the project file's holds only a &lt;header&gt; - no &lt;plate&gt;,
so no filament figures. Selecting it produced "missing metadata - wait for the
uploaded file to be processed", which is wrong: there is nothing to wait for.
Observed on a Bambu instance; the XML below is what those two files hold.

<details>
<summary>Methods (10)</summary>

**`setUp()`**

_No docstring._

**`test_projectFileIsRecognisedAsUnsliced()`**

_No docstring._

**`test_slicedFileIsNotFlagged()`**

_No docstring._

**`test_fileWithoutSliceInfoIsNotFlagged()`**

_No docstring._

**`test_nonZipIsNotFlagged()`**

_No docstring._

**`test_slicedSiblingIsFound()`**

_No docstring._

**`test_noSiblingWhenOnlyTheProjectFileIsOnStorage()`**

_No docstring._

**`test_slicedFileIsNotItsOwnSibling()`**

_No docstring._

**`test_plainGcodeHasNoSibling()`**

_No docstring._

**`test_deletedSiblingIsNoLongerNamed()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_PrintUsageEventPayload`

#### class `FakeSettings`

<details>
<summary>Methods (2)</summary>

**`get(keys)`**

_No docstring._

**`get_boolean(keys)`**

_No docstring._

</details>

#### class `FakeEventBus`

<details>
<summary>Methods (1)</summary>

**`fire(eventName, payload=None)`**

_No docstring._

</details>

#### class `FakeOdometer`

<details>
<summary>Methods (2)</summary>

**`getExtrusionAmount()`**

_No docstring._

**`reset_extruded_length()`**

_No docstring._

</details>

#### class `NotOnMoonraker`

#### class `FakePlugin`

Binds the real commitOdometerData/_sendPayload2EventBus/_calculateWeight from the
production class onto a stand-in, instead of driving the full SpoolmanagerPlugin
(which needs OctoPrint's plugin loader to inject self._printer etc).

<details>
<summary>Methods (1)</summary>

**`loadSelectedSpools()`**

_No docstring._

</details>

#### class `TestPrintUsageEventPayload`

Bases: `unittest.TestCase`

<details>
<summary>Methods (12)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_payloadCarriesUsageValuesOfThisJob()`**

_No docstring._

**`test_payloadUsageValuesMatchTheApiSnapshot()`**

_No docstring._

**`test_existingPayloadFieldsAreUnchanged()`**

_No docstring._

**`test_usedCostIsNoneWithoutPrice()`**

_No docstring._

**`test_usedWeightIsNoneWithoutDensity()`**

_No docstring._

**`test_printStatusIsNoneOnMidPrintSpoolChange()`**

_No docstring._

**`test_eventFiresForFailedAndCanceledPrints()`**

_No docstring._

**`test_sourceIsSlicedMetaDataWhenOdometerTrackedNothing()`**

_No docstring._

**`test_toolWithoutSpoolFiresNoEvent()`**

_No docstring._

**`test_toolWithoutExtrusionStillFiresWithZeroUsage()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_PrinterUploadAnalysis`

#### class `TestTeeStream`

Bases: `unittest.TestCase`

<details>
<summary>Methods (4)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_contentPassesThroughAndIsCopied()`**

_No docstring._

**`test_closedBeforeTheEndReportsIncomplete()`**

_No docstring._

</details>

#### class `TestPrinterUploadAnalysis`

Bases: `unittest.TestCase`

<details>
<summary>Methods (25)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_uploadToPrinterStorageIsAnalysed()`**

_No docstring._

**`test_theAnalysisIsPendingFromTheUploadUntilItsResultIsStored()`**

_No docstring._

**`test_aCopyForLocalStorageIsPendingOnlyUntilItsFileAdded()`**

_No docstring._

**`test_aCopyWhoseFileAddedNeverCameIsNotPendingForever()`**

_No docstring._

**`test_anAnalysisThatFailsIsNotPendingForever()`**

_No docstring._

**`test_theAnalysisKeepsSupportPointsAlongTheFile()`**

_No docstring._

**`test_usageAtAPositionFollowsTheFile()`**

_No docstring._

**`test_theLineEndIsTakenFromTheSizeOnThePrinter()`**

_No docstring._

**`test_positionsSurviveARestart()`**

_No docstring._

**`test_nothingIsKnownWithoutPositions()`**

_No docstring._

**`test_fileKeptUnderAnotherNameIsFound()`**

_No docstring._

**`test_uploadToLocalStorageIsDropped()`**

_No docstring._

**`test_fileOnDiskIsCopiedAndHandedOnUnchanged()`**

_No docstring._

**`test_abortedUploadIsNotAnalysed()`**

_No docstring._

**`test_removedFileIsForgotten()`**

_No docstring._

**`test_resultSurvivesARestart()`**

_No docstring._

**`test_newUploadWithoutExtrusionReplacesTheOldResult()`**

_No docstring._

**`test_failedTransferDropsTheResult()`**

_No docstring._

**`test_transferFailingWhileTheCopyIsAnalysedKeepsNothing()`**

_No docstring._

**`test_anEarlierFailedTransferDoesNotBlockTheNextUpload()`**

_No docstring._

**`test_staleFailureMarkersAreForgotten()`**

_No docstring._

**`test_failedTransferWithoutAPathIsIgnored()`**

_No docstring._

**`test_resultIsACopy()`**

_No docstring._

</details>

#### class `FakeConnection`

<details>
<summary>Methods (3)</summary>

**`current_storage_capabilities()`**

_No docstring._

**`upload_printer_file(*args, **kwargs)`**

_No docstring._

**`download_printer_file(*args, **kwargs)`**

_No docstring._

</details>

#### class `FakePrinter`

#### class `RecordingAnalysis`

<details>
<summary>Methods (1)</summary>

**`wrapUpload(path, fileObject)`**

_No docstring._

</details>

#### class `FakePlugin`

#### class `TestUploadPreprocessor`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`test_uploadIsCopiedForASerialPrinter(_)`**

_No docstring._

**`test_printerThatHandsFilesBackIsLeftAlone(_)`**

_No docstring._

**`test_nothingIsCopiedWhileUploadsToTheSdCardAreOff(_)`**

_No docstring._

**`test_nothingIsCopiedWithoutAConnection(_)`**

_No docstring._

**`test_otherFileTypesAreLeftAlone(_)`**

_No docstring._

</details>

#### class `RecordingConnection`

Bases: `FakeConnection`

<details>
<summary>Methods (3)</summary>

**`get_printer_files(*args, **kwargs)`**

_No docstring._

**`get_printer_file(*args, **kwargs)`**

_No docstring._

**`download_printer_file(path, *args, **kwargs)`**

_No docstring._

</details>

#### class `FakeDownloadPlugin`

#### class `TestPrinterFileDownload`

Bases: `unittest.TestCase`

<details>
<summary>Methods (2)</summary>

**`test_storageThatCannotBeReadIsNotAskedForTheFile()`**

_No docstring._

**`test_storageThatCanBeReadIsStillAsked()`**

_No docstring._

</details>

#### class `FakePrinterFile`

#### class `BlockingDownloadConnection`

Bases: `FakeConnection`

A printer whose download of a file takes until the test lets it finish.

<details>
<summary>Methods (3)</summary>

**`get_printer_files(*args, **kwargs)`**

_No docstring._

**`get_printer_file(*args, **kwargs)`**

_No docstring._

**`download_printer_file(path, *args, **kwargs)`**

_No docstring._

</details>

#### class `TestConcurrentPrinterFileReads`

Bases: `unittest.TestCase`

<details>
<summary>Methods (1)</summary>

**`test_secondCallerWaitsForTheFirstDownload()`**

_No docstring._

</details>

#### class `TestTransferFailedEvent`

Bases: `unittest.TestCase`

<details>
<summary>Methods (1)</summary>

**`test_theFilesPathOnThePrinterReachesTheAnalysis()`**

_No docstring._

</details>

#### class `MetaDataReadingPlugin`

_readingFilamentMetaData() on a job whose metadata lookup comes back empty.

#### class `TestMetaDataMissingWhileTheUploadIsAnalysed`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`test_aRunningAnalysisIsNoWarning()`**

_No docstring._

**`test_anAnalysisLandingDuringTheLookupIsNoWarningEither()`**

_No docstring._

**`test_aFileWithoutAnyAnalysisStillWarns()`**

_No docstring._

**`test_noSelectedJobIsNoWarning()`**

_No docstring._

**`test_aLocalFileIsNotMistakenForAnUpload()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (2)</summary>

**`FakeSerialConnection(uploadToSdEnabled=True)`**

_No docstring._

**`FakeDownloadingConnection()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_ProgressPrintUsage`

#### class `FakeSettings`

<details>
<summary>Methods (1)</summary>

**`get(keys)`**

_No docstring._

</details>

#### class `FakeEventBus`

<details>
<summary>Methods (1)</summary>

**`fire(eventName, payload=None)`**

_No docstring._

</details>

#### class `FakeOdometer`

<details>
<summary>Methods (2)</summary>

**`getExtrusionAmount()`**

_No docstring._

**`reset_extruded_length()`**

_No docstring._

</details>

#### class `NotOnMoonraker`

#### class `OnMoonraker`

#### class `FakeAnalysis`

<details>
<summary>Methods (1)</summary>

**`usageAtPosition(path, filePosition, fileSizeOnPrinter=None)`**

_No docstring._

</details>

#### class `FakePlugin`

<details>
<summary>Methods (2)</summary>

**`loadSelectedSpools()`**

_No docstring._

**`events(eventName)`**

_No docstring._

</details>

#### class `TestBookingByProgress`

Bases: `_ProgressBookingTestCase`

<details>
<summary>Methods (15)</summary>

**`test_canceledJobBooksTheSlicedShareUpToItsProgress()`**

_No docstring._

**`test_failedJobBooksItToo()`**

_No docstring._

**`test_finishedJobBooksTheSlicedPlanAsBefore()`**

_No docstring._

**`test_theEndReportedTwiceBooksOnce()`**

_No docstring._

**`test_aJobThatEndedWithinAMinuteBooksNothing()`**

_No docstring._

**`test_withoutAProgressNothingIsBooked()`**

_No docstring._

**`test_aProgressOfZeroBooksNothing()`**

_No docstring._

**`test_aStreamedJobKeepsItsOdometerValue()`**

_No docstring._

**`test_aToolTheOdometerMissedIsNotEstimatedWhenAnotherWasCounted()`**

_No docstring._

**`test_aPauseThatBookedCountedUsageBlocksTheEstimate()`**

_No docstring._

**`test_aPauseThatCountedNothingStillAllowsTheEstimate()`**

_No docstring._

**`test_aMultiToolJobIsSplitBySlicedShares()`**

_No docstring._

**`test_theSdFilePositionWinsOverTheProgress()`**

_No docstring._

**`test_klippersCountWinsOverTheProgress()`**

_No docstring._

**`test_toolWithoutSpoolWarnsWithTheEstimate()`**

_No docstring._

</details>

#### class `TestJobEndProgress`

Bases: `unittest.TestCase`

<details>
<summary>Methods (4)</summary>

**`test_theEventPayloadIsTakenFirst()`**

_No docstring._

**`test_thePrintersCompletionIsTheFallback()`**

_No docstring._

**`test_outOfRangeValuesAreClamped()`**

_No docstring._

**`test_nothingKnownIsNone()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_QRCodeLabels`

QR code image, printable label view and the colour swatch CSS behind it.

#### class `FakeSettings`

<details>
<summary>Methods (2)</summary>

**`get(path, *args, **kwargs)`**

_No docstring._

**`get_boolean(path, *args, **kwargs)`**

_No docstring._

</details>

#### class `FakePlugin`

#### Functions

<details>
<summary>Functions (13)</summary>

**`database_manager()`**

_No docstring._

**`app()`**

_No docstring._

**`store_spool(manager, **values)`**

_No docstring._

**`image_bytes(response)`**

_No docstring._

**`test_color_css(color, css)`**

_No docstring._

**`test_special_color_css()`**

_No docstring._

**`test_label_view_of_a_spool(database_manager, app)`**

_No docstring._

**`test_label_view_falls_back_to_the_default_label_size(database_manager, app, width, height)`**

_No docstring._

**`test_label_view_without_color(database_manager, app)`**

_No docstring._

**`test_preview_qr_code_with_colors_from_the_request(database_manager, app)`**

_No docstring._

**`test_qr_code_with_a_url_prefix_from_the_request(database_manager, app)`**

_No docstring._

**`test_qr_code_with_the_configured_url_prefix(database_manager, app)`**

_No docstring._

**`test_qr_code_for_an_unknown_spool(database_manager, app)`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_ReadTagMatch`

#### class `TestReadTagMatch`

Bases: `unittest.TestCase`

<details>
<summary>Methods (9)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_the_spool_id_on_the_tag_wins_over_the_uid_key()`**

_No docstring._

**`test_a_tag_whose_uid_was_never_taught_in_is_still_found()`**

_No docstring._

**`test_id_and_uid_naming_the_same_spool_is_no_conflict()`**

_No docstring._

**`test_an_id_naming_no_spool_here_falls_back_to_the_uid()`**

_No docstring._

**`test_an_id_naming_a_template_is_not_a_match()`**

_No docstring._

**`test_a_vendor_tag_is_still_matched_by_its_uid_alone()`**

_No docstring._

**`test_no_spool_at_all()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_RequiredWeight`

Whether the selected spools hold enough filament for the sliced job.

#### class `FakeSettings`

<details>
<summary>Methods (1)</summary>

**`get_int(path, *args, **kwargs)`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (12)</summary>

**`plugin()`**

_No docstring._

**`spool(name='PLA', diameter=1.75, density=1.24, total=1000.0, used=0.0)`**

_No docstring._

**`weight(length, diameter=1.75, density=1.24)`**

_No docstring._

**`messages(plugin)`**

_No docstring._

**`test_job_without_filament_figures(plugin)`**

_No docstring._

**`test_unsliced_project_file_is_reported(plugin)`**

_No docstring._

**`test_enough_filament_and_an_empty_tool(plugin)`**

_No docstring._

**`test_not_enough_including_the_safety_length(plugin)`**

_No docstring._

**`test_missing_spool_attributes_are_reported(plugin)`**

_No docstring._

**`test_values_that_are_not_numbers_are_reported(plugin)`**

_No docstring._

**`test_problems_are_silent_without_warning(plugin)`**

_No docstring._

**`test_single_tool_check(plugin)`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_RfidKeyCollision`

#### class `TestIsAmbiguous`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`test_a_single_matching_spool_is_not_ambiguous()`**

_No docstring._

**`test_two_matching_spools_are_ambiguous()`**

_No docstring._

**`test_no_matching_spool_is_not_ambiguous()`**

_No docstring._

**`test_an_unavailable_count_is_not_reported_as_ambiguous()`**

_No docstring._

**`test_a_non_numeric_count_is_not_reported_as_ambiguous()`**

_No docstring._

</details>

#### class `TestIsForeignTagFormat`

Bases: `unittest.TestCase`

<details>
<summary>Methods (9)</summary>

**`test_tigertag_is_foreign()`**

_No docstring._

**`test_openprinttag_is_foreign()`**

_No docstring._

**`test_the_parser_ids_of_the_read_path_are_foreign_too()`**

_No docstring._

**`test_our_own_extended_format_is_not_foreign()`**

_No docstring._

**`test_our_own_ntag_extended_format_is_not_foreign()`**

_No docstring._

**`test_legacy_spool_id_format_is_not_foreign()`**

_No docstring._

**`test_openspool_is_not_treated_as_foreign()`**

_No docstring._

**`test_an_unknown_format_is_not_reported_as_foreign()`**

_No docstring._

**`test_a_missing_format_is_not_reported_as_foreign()`**

_No docstring._

</details>

#### class `TestIsForeignTagPayload`

Bases: `unittest.TestCase`

<details>
<summary>Methods (4)</summary>

**`test_extended_without_id_is_foreign()`**

_No docstring._

**`test_extended_with_id_is_not_foreign()`**

_No docstring._

**`test_legacy_is_not_foreign()`**

_No docstring._

**`test_an_unfinished_read_is_not_reported_as_foreign()`**

_No docstring._

</details>

#### class `TestDescribeMatch`

Bases: `unittest.TestCase`

<details>
<summary>Methods (11)</summary>

**`test_the_reported_case_is_flagged_as_a_foreign_tag()`**

_No docstring._

**`test_a_snapmaker_spool_read_from_either_side_gets_no_caveat()`**

_No docstring._

**`test_two_spools_sharing_a_key_are_flagged_as_ambiguous()`**

_No docstring._

**`test_a_foreign_tag_that_is_also_ambiguous_reports_both()`**

_No docstring._

**`test_the_firmware_id_source_alone_is_enough()`**

_No docstring._

**`test_a_caller_with_no_tag_evidence_reports_nothing()`**

_No docstring._

**`test_format_and_id_source_agree_for_our_own_tag()`**

_No docstring._

**`test_a_foreign_format_the_plugin_wrote_itself_is_a_legitimate_match()`**

_No docstring._

**`test_an_own_write_does_not_hide_a_second_spool_on_the_key()`**

_No docstring._

**`test_only_an_own_write_lifts_the_flag()`**

_No docstring._

**`test_both_flags_are_always_present()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_RfidTagKeySource`

#### class `TestTeachInMarksAnOwnWrite`

Bases: `_DatabaseTestCase`

<details>
<summary>Methods (4)</summary>

**`test_the_taught_key_is_recorded_as_the_plugins_own_write()`**

_No docstring._

**`test_rewriting_a_tag_the_spool_already_has_the_key_of_marks_it_as_own_write()`**

_No docstring._

**`test_marking_the_source_needs_the_key_to_still_match()`**

_No docstring._

**`test_a_refused_teach_in_changes_nothing()`**

_No docstring._

</details>

#### class `TestSavingASpool`

Bases: `unittest.TestCase`

<details>
<summary>Methods (4)</summary>

**`test_editing_the_key_by_hand_forgets_where_it_came_from()`**

_No docstring._

**`test_clearing_the_key_forgets_it_too()`**

_No docstring._

**`test_a_save_that_keeps_the_key_keeps_the_source()`**

_No docstring._

**`test_a_client_cannot_set_the_source()`**

_No docstring._

</details>

#### class `TestDescribingAMatch`

Bases: `_DatabaseTestCase`

<details>
<summary>Methods (3)</summary>

**`test_a_tigertag_the_plugin_wrote_itself_is_no_foreign_tag()`**

_No docstring._

**`test_a_manufacturers_tigertag_sharing_a_key_is()`**

_No docstring._

**`test_an_own_write_still_reports_a_second_spool_on_the_key()`**

_No docstring._

</details>

#### class `TestAnOwnWriteOnTheReader`

Bases: `_DatabaseTestCase`

<details>
<summary>Methods (7)</summary>

**`test_a_tag_the_plugin_wrote_is_no_foreign_payload_to_guard()`**

_No docstring._

**`test_a_key_that_was_typed_in_does_not_lift_the_guard()`**

_No docstring._

**`test_an_unknown_vendor_tag_stays_guarded()`**

_No docstring._

**`test_a_truncated_uid_never_lifts_the_guard()`**

_No docstring._

**`test_the_nfc_status_names_the_spool_an_own_write_belongs_to()`**

_No docstring._

**`test_the_nfc_status_of_a_vendor_tag_reports_no_own_write()`**

_No docstring._

**`test_an_own_extended_tag_is_not_looked_up()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_RfidTagUid`

#### class `TestIsPlausibleTagUid`

Bases: `unittest.TestCase`

<details>
<summary>Methods (4)</summary>

**`test_acceptsRealUidLengths()`**

_No docstring._

**`test_rejectsTruncatedAnticollisionResult()`**

_No docstring._

**`test_rejectsOtherImpossibleLengths()`**

_No docstring._

**`test_rejectsEmptyAndNone()`**

_No docstring._

</details>

#### class `TestTruncatedUidProducesWrongKey`

Bases: `unittest.TestCase`

<details>
<summary>Methods (2)</summary>

**`test_fragmentDerivesDifferentKeyThanFullUid()`**

_No docstring._

**`test_deriveRfidTagKeyAloneCannotDetectTruncation()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_RfidTeachIn`

#### class `TestEvaluateTeachIn`

Bases: `unittest.TestCase`

<details>
<summary>Methods (12)</summary>

**`test_fresh_spool_is_taught()`**

_No docstring._

**`test_no_uid_is_a_graceful_noop()`**

_No docstring._

**`test_unchanged_key_is_a_noop()`**

_No docstring._

**`test_different_existing_key_is_blocked_without_force()`**

_No docstring._

**`test_different_existing_key_is_overridden_with_force()`**

_No docstring._

**`test_collision_with_another_spool_is_blocked_without_force()`**

_No docstring._

**`test_collision_with_another_spool_is_overridden_with_force()`**

_No docstring._

**`test_conflict_with_the_target_spool_itself_is_not_a_collision()`**

_No docstring._

**`test_no_uid_takes_precedence_over_everything_else()`**

_No docstring._

**`test_legacy_suffix_key_is_upgraded_without_force()`**

_No docstring._

**`test_unrelated_short_key_still_blocks_a_full_uid()`**

_No docstring._

**`test_legacy_upgrade_still_respects_a_collision()`**

_No docstring._

</details>

#### class `TestIsLegacySuffixKeyOf`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`test_suffix_of_a_full_uid_is_legacy()`**

_No docstring._

**`test_other_short_key_is_not_legacy()`**

_No docstring._

**`test_equal_short_keys_are_not_legacy()`**

_No docstring._

**`test_full_uid_is_never_the_legacy_form_of_a_short_key()`**

_No docstring._

**`test_missing_keys_are_not_legacy()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_SaveSpoolRoundTrip`

#### class `TestLabels`

Bases: `unittest.TestCase`

<details>
<summary>Methods (4)</summary>

**`test_a_list_is_stored_as_before()`**

_No docstring._

**`test_json_text_is_not_wrapped_again()`**

_No docstring._

**`test_plain_text_is_one_label()`**

_No docstring._

**`test_missing_empty_or_odd_values_store_no_labels()`**

_No docstring._

</details>

#### class `TestNoteDeltaFormat`

Bases: `unittest.TestCase`

<details>
<summary>Methods (3)</summary>

**`test_an_object_is_stored_as_before()`**

_No docstring._

**`test_json_text_is_not_wrapped_again()`**

_No docstring._

**`test_missing_stays_null()`**

_No docstring._

</details>

#### class `TestDates`

Bases: `unittest.TestCase`

<details>
<summary>Methods (4)</summary>

**`test_the_iso_keys_win()`**

_No docstring._

**`test_a_cleared_iso_key_stays_cleared()`**

_No docstring._

**`test_the_display_form_is_used_when_the_iso_key_is_absent()`**

_No docstring._

**`test_an_unreadable_display_date_is_reported()`**

_No docstring._

</details>

#### class `TestGetAnswerRoundTrip`

Bases: `unittest.TestCase`

<details>
<summary>Methods (1)</summary>

**`test_saving_the_get_answer_back_changes_nothing()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_SchemeVersionParsing`

#### class `TestSchemeVersionParsing`

Bases: `unittest.TestCase`

<details>
<summary>Methods (8)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_single_digit_version_is_read_whole()`**

_No docstring._

**`test_two_digit_version_is_read_whole()`**

_No docstring._

**`test_the_next_two_digit_version_is_read_whole()`**

_No docstring._

**`test_the_old_parse_would_have_failed_this()`**

_No docstring._

**`test_surrounding_whitespace_does_not_break_the_parse()`**

_No docstring._

**`test_a_non_numeric_version_raises_rather_than_silently_becoming_a_number()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_SdPositionPrintUsage`

#### class `FakeSettings`

<details>
<summary>Methods (1)</summary>

**`get(keys)`**

_No docstring._

</details>

#### class `FakeEventBus`

<details>
<summary>Methods (1)</summary>

**`fire(eventName, payload=None)`**

_No docstring._

</details>

#### class `FakeOdometer`

<details>
<summary>Methods (2)</summary>

**`getExtrusionAmount()`**

_No docstring._

**`reset_extruded_length()`**

_No docstring._

</details>

#### class `NotOnMoonraker`

#### class `OnMoonraker`

#### class `FakeAnalysis`

<details>
<summary>Methods (1)</summary>

**`usageAtPosition(path, filePosition, fileSizeOnPrinter=None)`**

_No docstring._

</details>

#### class `FakePlugin`

<details>
<summary>Methods (2)</summary>

**`loadSelectedSpools()`**

_No docstring._

**`events(eventName)`**

_No docstring._

</details>

#### class `TestBookingBySdPosition`

Bases: `_SdBookingTestCase`

<details>
<summary>Methods (12)</summary>

**`test_canceledJobBooksTheExtrusionUpToTheFilePosition()`**

_No docstring._

**`test_failedJobBooksItToo()`**

_No docstring._

**`test_finishedJobBooksTheSlicedPlanAsBefore()`**

_No docstring._

**`test_aPauseBooksNothingAndTheCancelEverythingUpToThere()`**

_No docstring._

**`test_theEndReportedTwiceBooksOnce()`**

_No docstring._

**`test_aJobThatEndedWithinAMinuteBooksNothing()`**

_No docstring._

**`test_withoutAFilePositionNothingIsBooked()`**

_No docstring._

**`test_aFileNeverAnalysedBooksNothing()`**

_No docstring._

**`test_aPositionBeforeTheFirstExtrusionBooksNothing()`**

_No docstring._

**`test_aLocalJobIsNotLookedUp()`**

_No docstring._

**`test_klippersCountWinsOverTheFilePosition()`**

_No docstring._

**`test_toolWithoutSpoolWarnsWithTheEstimate()`**

_No docstring._

</details>

#### class `TestJobEndFilePosition`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`test_theEventPayloadIsTakenFirst()`**

_No docstring._

**`test_thePrinterIsAskedWhenTheEventHasNoPosition()`**

_No docstring._

**`test_theLastSdStatusReportIsTheLastResort()`**

_No docstring._

**`test_aNotPrintingReportLeavesTheLastPosition()`**

_No docstring._

**`test_nothingKnownIsNothing()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_SettingsOnlyEndpoints`

#### class `TestSettingsOnlyEndpoints`

Bases: `unittest.TestCase`

<details>
<summary>Methods (2)</summary>

**`setUp()`**

_No docstring._

**`test_rejectedWithoutSettingsPermission()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_ShortJobEndLog`

#### class `FakeConnector`

#### class `FakePlugin`

<details>
<summary>Methods (1)</summary>

**`logged()`**

_No docstring._

</details>

#### class `TestShortJobEndLog`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`test_a_short_finished_job_still_says_why_nothing_is_booked()`**

_No docstring._

**`test_a_cancel_is_not_called_finished()`**

_No docstring._

**`test_a_short_cancel_on_moonraker_names_what_is_skipped()`**

_No docstring._

**`test_a_pause_logs_nothing()`**

_No docstring._

**`test_without_the_u1_manager_there_is_no_moonraker_connection()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_SpoolSelectionEvents`

#### class `FakeSettings`

<details>
<summary>Methods (4)</summary>

**`get(keys)`**

_No docstring._

**`get_boolean(keys)`**

_No docstring._

**`set(keys, value)`**

_No docstring._

**`save()`**

_No docstring._

</details>

#### class `FakeEventBus`

<details>
<summary>Methods (1)</summary>

**`fire(eventName, payload=None)`**

_No docstring._

</details>

#### class `FakePlugin`

Binds the real _selectSpool/_announceSpoolSelectionChange/loadSelectedSpools/
_sendPayload2EventBus methods from the production classes onto a lightweight
stand-in, instead of driving the full SpoolmanagerPlugin (which needs OctoPrint's
plugin loader to inject self._printer, self._plugin_manager, etc).

<details>
<summary>Methods (1)</summary>

**`checkRemainingFilament(forToolIndex=None, shouldWarn=True)`**

_No docstring._

</details>

#### class `TestSpoolSelectionEvents`

Bases: `unittest.TestCase`

<details>
<summary>Methods (9)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_loadSelectedSpoolsFiresNoEvents()`**

_No docstring._

**`test_selectingDifferentSpoolFiresOneSelectedEvent()`**

_No docstring._

**`test_selectingSameSpoolTwiceFiresOnlyOnce()`**

_No docstring._

**`test_clearingOccupiedToolFiresDeselected()`**

_No docstring._

**`test_clearingAlreadyEmptyToolFiresNothing()`**

_No docstring._

**`test_movingSpoolBetweenToolsFiresDeselectThenSelect()`**

_No docstring._

**`test_spoolDeletedUnderneathToolFiresDeselected()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_SpoolsOnUnusedTools`

#### class `FakeSettings`

<details>
<summary>Methods (4)</summary>

**`get(keys)`**

_No docstring._

**`get_boolean(keys)`**

_No docstring._

**`set(keys, value)`**

_No docstring._

**`save()`**

_No docstring._

</details>

#### class `FakePrinterProfileManager`

<details>
<summary>Methods (1)</summary>

**`get_current_or_default()`**

_No docstring._

</details>

#### class `FakePlugin`

Binds the real allowed_to_print/loadSelectedSpools onto a lightweight stand-in - the
full SpoolmanagerPlugin needs OctoPrint's plugin loader to inject _printer,
_file_manager and friends. The filament metadata is injected directly, standing in for
_readingFilamentMetaData()'s gcode-analysis lookup.

<details>
<summary>Methods (1)</summary>

**`checkRemainingFilament(forToolIndex=None, shouldWarn=True)`**

_No docstring._

</details>

#### class `TestSpoolsOnUnusedTools`

Bases: `unittest.TestCase`

<details>
<summary>Methods (8)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_spoolOnUnusedToolIsReported()`**

_No docstring._

**`test_spoolOnUsedToolIsNotReported()`**

_No docstring._

**`test_emptyUnusedToolIsNotReported()`**

_No docstring._

**`test_multipleSpoolsOnUnusedToolsAreAllReported()`**

_No docstring._

**`test_noMetadataReportsNoUnusedTools()`**

_No docstring._

**`test_hintSuppressedWhenWarningDisabled()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_StringUtilsConversions`

Formatting and conversion helpers of StringUtils.

#### Functions

<details>
<summary>Functions (11)</summary>

**`test_multiple_replace()`**

_No docstring._

**`test_seconds_to_text(seconds, text)`**

_No docstring._

**`test_format_time_delta()`**

_No docstring._

**`test_compact_time_delta(delta, text)`**

_No docstring._

**`test_compact_time_delta_needs_a_timedelta()`**

_No docstring._

**`test_format_save()`**

_No docstring._

**`test_format_date_time(capsys)`**

_No docstring._

**`test_number_formatting(value, as_float, as_int)`**

_No docstring._

**`test_date_parsing()`**

_No docstring._

**`test_empty_checks()`**

_No docstring._

**`test_byte_and_text_conversions()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_TableQueryFilters`

#### class `TestMaterialFilter`

Bases: `unittest.TestCase`

<details>
<summary>Methods (7)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_pickedMaterialsWithEveryColourDeselected()`**

_No docstring._

**`test_pickedMaterialsWithAllColours()`**

_No docstring._

**`test_pickedMaterialsAndColoursNarrowEachOther()`**

_No docstring._

**`test_noMaterialSelectedLeavesTheSpoolsWithoutMaterial()`**

_No docstring._

**`test_allMaterialsDoNotFilter()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_TagFormatDates`

#### class `TestDateEncodingRoundTrip`

Bases: `unittest.TestCase`

<details>
<summary>Methods (3)</summary>

**`test_timestamp_survives_day_plus_minute_of_day()`**

_No docstring._

**`test_plain_date_has_no_time_of_day()`**

_No docstring._

**`test_unset_stays_unset()`**

_No docstring._

</details>

#### class `TestValuesFitTheWireFormat`

Bases: `unittest.TestCase`

<details>
<summary>Methods (3)</summary>

**`test_minute_of_day_never_reaches_the_uint16_sentinel()`**

_No docstring._

**`test_minutes_since_epoch_would_have_overflowed()`**

_No docstring._

**`test_day_field_still_fits_for_a_long_time()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_TagFormats`

#### class `TestRegistry`

Bases: `unittest.TestCase`

<details>
<summary>Methods (2)</summary>

**`test_tigertag_entry_exists_and_starts_unsupported()`**

_No docstring._

**`test_tigertag_is_a_recognized_ntag_setting_value()`**

_No docstring._

</details>

#### class `TestFormatForTagTypeNeverReturnsUnsupported`

Bases: `unittest.TestCase`

<details>
<summary>Methods (3)</summary>

**`test_an_unsupported_ntag_setting_falls_back_to_openspool()`**

_No docstring._

**`test_unset_ntag_setting_defaults_to_openspool()`**

_No docstring._

**`test_known_supported_ntag_settings_still_resolve_normally()`**

_No docstring._

</details>

#### class `TestBuildTigerTagPayload`

Bases: `unittest.TestCase`

<details>
<summary>Methods (8)</summary>

**`setUp()`**

_No docstring._

**`test_all_six_required_id_keys_are_present_in_the_payload()`**

_No docstring._

**`test_resolvable_fields_produce_expected_ids()`**

_No docstring._

**`test_finish_resolves_to_tigertags_aspect_spelling()`**

_No docstring._

**`test_second_aspect_states_the_colour_count()`**

_No docstring._

**`test_a_finish_never_becomes_a_colour_count()`**

_No docstring._

**`test_unresolvable_fields_are_omitted_not_guessed()`**

_No docstring._

**`test_payload_still_carries_the_common_field_set()`**

_No docstring._

</details>

#### class `TestRoundTripAgainstTheReadParser`

Bases: `unittest.TestCase`

The write-side id resolution and the read-side TigerTagTagParser must agree on
the same byte layout - this builds a tag from the write payload's resolved ids using
the exact same layout _tigerTagImage() in test_FilamentTagParsers.py uses, then reads
it back and checks the spool comes out the same. Catches any drift between what this
plugin writes and what it (or a real TigerTag reader) reads back.

<details>
<summary>Methods (2)</summary>

**`setUp()`**

_No docstring._

**`test_write_then_read_round_trips_material_and_diameter()`**

_No docstring._

</details>

#### class `TestBuildFullSpoolPayloadCarriesTheOffsetAndToleranceFields`

Bases: `unittest.TestCase`

The shared extended payload (_buildFullSpoolPayload, used by octoscaleExtended,
ntagExtended and nfcvExtended alike) used to omit diameterTolerance,
enclosureTemperature and the three temperature offset fields entirely - the firmware
has known these keys since v1/v2 (confirmed against the firmware source by RED
FALCON/octoscale-46, and this plugin's own OctoScaleExtended*TagParser read classes
already extract diameterTolerance and the three offsets from the wire format), but
the write side never sent them. These tests guard against that gap reopening.

<details>
<summary>Methods (3)</summary>

**`test_all_five_fields_are_present_in_the_payload()`**

_No docstring._

**`test_present_across_every_extended_format_not_just_classic()`**

_No docstring._

**`test_unset_offsets_are_sent_as_none_not_a_guessed_zero()`**

_No docstring._

</details>

#### class `TestSpoolColorCount`

Bases: `unittest.TestCase`

<details>
<summary>Methods (1)</summary>

**`test_counts_like_the_firmware()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_TigerTagIdService`

#### class `FakeResponse`

<details>
<summary>Methods (2)</summary>

**`raise_for_status()`**

_No docstring._

**`iter_content(chunk_size)`**

_No docstring._

</details>

#### class `FakeSession`

<details>
<summary>Methods (1)</summary>

**`get(url, **kwargs)`**

_No docstring._

</details>

#### class `TigerTagIdServiceTest`

Bases: `unittest.TestCase`

<details>
<summary>Methods (11)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_fetches_all_sections_and_resolves_label_and_reverse()`**

_No docstring._

**`test_second_call_within_ttl_does_not_refetch()`**

_No docstring._

**`test_disabled_never_fetches_and_uses_fallback()`**

_No docstring._

**`test_all_sections_failing_on_first_ever_fetch_falls_back_to_shipped_snapshot()`**

_No docstring._

**`test_one_section_failing_keeps_the_others_and_reports_stale()`**

_No docstring._

**`test_partial_failure_keeps_previously_fetched_sections()`**

_No docstring._

**`test_etag_304_keeps_previous_section_data()`**

_No docstring._

**`test_status_reports_section_counts()`**

_No docstring._

**`test_next_refresh_is_jittered_within_ttl_window()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_U1RfidManager`

#### class `FakeSettings`

<details>
<summary>Methods (2)</summary>

**`get_boolean(keys)`**

_No docstring._

**`get(keys)`**

_No docstring._

</details>

#### class `FakeConnectorPlugin`

#### class `FakePluginManager`

#### class `FakePrinter`

<details>
<summary>Methods (1)</summary>

**`is_printing()`**

_No docstring._

</details>

#### class `FakeSpoolModel`

#### class `FakeDatabaseManager`

<details>
<summary>Methods (2)</summary>

**`loadSpoolByRfidTagKey(rfidTagKey)`**

_No docstring._

**`loadSpool(databaseId)`**

_No docstring._

</details>

#### class `FakePlugin`

<details>
<summary>Methods (1)</summary>

**`selectSpoolForTool(toolIndex, databaseId)`**

_No docstring._

</details>

#### class `TestNormalizeCardUid`

Bases: `unittest.TestCase`

<details>
<summary>Methods (10)</summary>

**`test_byteArrayEncodesToUppercaseHex()`**

_No docstring._

**`test_singleByteIsZeroPadded()`**

_No docstring._

**`test_emptyChannelReportsAsPlainZero()`**

_No docstring._

**`test_emptyListMeansNoTag()`**

_No docstring._

**`test_allZeroBytesMeansNoTag()`**

_No docstring._

**`test_noneMeansNoTag()`**

_No docstring._

**`test_integerFallbackForADeviatingFirmwareBuild()`**

_No docstring._

**`test_stringIsNormalizedAndSeparatorsStripped()`**

_No docstring._

**`test_stringOfAllZerosMeansNoTag()`**

_No docstring._

**`test_lookupAndTeachingMustAgree()`**

_No docstring._

</details>

#### class `TestDeriveRfidTagKey`

Bases: `unittest.TestCase`

<details>
<summary>Methods (10)</summary>

**`test_takesLastFourHexChars()`**

_No docstring._

**`test_bothSidesOfARealSpoolAgree()`**

_No docstring._

**`test_exactlyFourCharsIsReturnedAsIs()`**

_No docstring._

**`test_shorterThanFourCharsReturnsNone()`**

_No docstring._

**`test_emptyStringReturnsNone()`**

_No docstring._

**`test_noneReturnsNone()`**

_No docstring._

**`test_sevenByteUidIsKeyedWhole()`**

_No docstring._

**`test_eightByteUidIsKeyedWhole()`**

_No docstring._

**`test_sevenByteUidsSharingTheirSuffixGetDistinctKeys()`**

_No docstring._

**`test_oddLengthIsNotMistakenForASevenByteUid()`**

_No docstring._

</details>

#### class `TestExtractTagMetadata`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`test_realTagPayloadFromALiveU1()`**

_No docstring._

**`test_firmwarePlaceholdersAreDropped()`**

_No docstring._

**`test_alphaZeroIsMeaningfulNotUnset()`**

_No docstring._

**`test_nonDictInputYieldsEmptyMetadata()`**

_No docstring._

**`test_missingFieldsAreSimplyAbsent()`**

_No docstring._

</details>

#### class `TestDetectionChain`

Bases: `unittest.TestCase`

<details>
<summary>Methods (9)</summary>

**`test_allStagesPassWithALiveU1Snapshot()`**

_No docstring._

**`test_connectorPluginMissingStopsAtStageOne()`**

_No docstring._

**`test_connectorInstalledButDisabledStopsAtStageOne()`**

_No docstring._

**`test_nonMoonrakerPrinterStopsAtStageTwo()`**

_No docstring._

**`test_noConnectionStateAtAllStopsAtStageTwo()`**

_No docstring._

**`test_stockFirmwareStopsAtStageFour()`**

_No docstring._

**`test_stageThreeIsInformativeOnlyNeverBlocking()`**

_No docstring._

**`test_refreshStartsAndStopsBasedOnChainAndSetting()`**

_No docstring._

**`test_refreshStopsWhenDisabledEvenIfChainPasses()`**

_No docstring._

</details>

#### class `TestChannelHandling`

Bases: `unittest.TestCase`

<details>
<summary>Methods (10)</summary>

**`test_knownUidSelectsSpoolForMatchingChannel()`**

_No docstring._

**`test_sameUidDoesNotFireTwice()`**

_No docstring._

**`test_unknownUidReportsWithoutSelecting()`**

_No docstring._

**`test_tagRemovalForgetsStateWithoutDeselecting()`**

_No docstring._

**`test_reinsertingTheSameTagFiresAgainAfterRemoval()`**

_No docstring._

**`test_channelsAreIndependent()`**

_No docstring._

**`test_knownUidClearsAnyPriorUnknownEntryForThatChannel()`**

_No docstring._

**`test_bothPhysicalTagsOfASpoolResolveToTheSameEntry()`**

_No docstring._

**`test_legacySuffixKeyNoLongerCapturesASevenByteTag()`**

_No docstring._

**`test_sevenByteTagsSharingTheirSuffixSelectTheirOwnSpools()`**

_No docstring._

</details>

#### class `TestHandleMessage`

Bases: `unittest.TestCase`

<details>
<summary>Methods (3)</summary>

**`test_notifyStatusUpdatePushIsParsed()`**

_No docstring._

**`test_queryResponseResultIsParsed()`**

_No docstring._

**`test_messagesWithoutFilamentDetectAreIgnored()`**

_No docstring._

</details>

#### class `TestUnknownTagOffersSelectedSpool`

Bases: `unittest.TestCase`

<details>
<summary>Methods (6)</summary>

**`test_namesTheSpoolSelectedForTheChannelsTool()`**

_No docstring._

**`test_reportsAnAlreadyAssignedKeySoTheDialogCanWarn()`**

_No docstring._

**`test_noSpoolSelectedForThatTool()`**

_No docstring._

**`test_channelBeyondTheSelectedToolsList()`**

_No docstring._

**`test_selectedSpoolDeletedInTheMeantime()`**

_No docstring._

**`test_databaseErrorStillReportsTheTag()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_UnslicedJobFileResponse`

#### class `FakeSettings`

<details>
<summary>Methods (4)</summary>

**`get(keys)`**

_No docstring._

**`get_boolean(keys)`**

_No docstring._

**`set(keys, value)`**

_No docstring._

**`save()`**

_No docstring._

</details>

#### class `FakePrinterProfileManager`

<details>
<summary>Methods (1)</summary>

**`get_current_or_default()`**

_No docstring._

</details>

#### class `FakePlugin`

Runs the real endpoint; only the metadata lookup is stood in for.

<details>
<summary>Methods (1)</summary>

**`checkRemainingFilament(forToolIndex=None, shouldWarn=True)`**

_No docstring._

</details>

#### class `TestUnslicedJobFileResponse`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_unslicedProjectFileIsReportedWithItsSlicedSibling()`**

_No docstring._

**`test_unslicedFileWithoutSiblingStillFlagsTheCause()`**

_No docstring._

**`test_ordinaryMissingMetadataIsNotFlaggedAsUnsliced()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_UnverifiableSpoolId`

#### class `TestIsSpoolIdUnverifiable`

Bases: `unittest.TestCase`

<details>
<summary>Methods (9)</summary>

**`test_legacy_id_pointing_at_no_spool_is_unverifiable()`**

_No docstring._

**`test_legacy_id_of_a_known_spool_stays_normal()`**

_No docstring._

**`test_extended_tag_is_trusted_even_without_an_occupancy_verdict()`**

_No docstring._

**`test_extended_tag_whose_id_is_unknown_is_still_trusted()`**

_No docstring._

**`test_extended_payload_outranks_a_foreign_verdict()`**

_No docstring._

**`test_genuine_vendor_tag_without_an_id_is_not_affected()`**

_No docstring._

**`test_blank_tag_confirmed_empty_is_not_affected()`**

_No docstring._

**`test_older_firmware_without_an_occupancy_field_stays_normal()`**

_No docstring._

**`test_occupancy_empty_with_an_id_stays_normal()`**

_No docstring._

</details>

#### class `TestForeignExtendedPayloadIsSeparateFromUnverifiable`

Bases: `unittest.TestCase`

A TigerTag/OpenPrintTag (firmware idSource "extendedNoId") must NOT come out of this
module as "unverifiable": it carries no id at all, so there is no id to doubt. It is
handled by its own frontend guard (hasForeignExtendedPayload). These tests pin that
separation so a later change cannot quietly merge the two cases - they need opposite
treatment, one warns about an id, the other protects somebody else's payload.

<details>
<summary>Methods (2)</summary>

**`test_tigertag_has_no_id_so_it_is_not_unverifiable()`**

_No docstring._

**`test_openprinttag_behaves_the_same()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_databaseSchemeChain`

#### class `TestSchemeMigrationChain`

Bases: `unittest.TestCase`

<details>
<summary>Methods (3)</summary>

**`setUp()`**

_No docstring._

**`test_fullUpgradeRunsEveryStepUpToTheCurrentVersion()`**

_No docstring._

**`test_everyMigrationMethodIsPartOfTheChain()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_databaseSchemeV12`

#### class `TestDatabaseSchemeV12`

Bases: `unittest.TestCase`

<details>
<summary>Methods (8)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_migration_adds_the_three_columns()`**

_No docstring._

**`test_migration_records_the_new_version()`**

_No docstring._

**`test_running_the_migration_twice_is_a_no_op()`**

_No docstring._

**`test_migration_on_an_already_current_schema_is_a_no_op()`**

_No docstring._

**`test_existing_rows_survive_the_migration()`**

_No docstring._

**`test_td_accepts_a_fractional_value()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_databaseSchemeV14`

#### class `TestDatabaseSchemeV14`

Bases: `unittest.TestCase`

<details>
<summary>Methods (4)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_migration_adds_the_column_and_bumps_the_version()`**

_No docstring._

**`test_second_run_against_the_same_schema_is_a_noop()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_loadSpoolByCode`

#### class `TestLoadSpoolByCode`

Bases: `unittest.TestCase`

<details>
<summary>Methods (8)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_regularSpoolWithNullIsTemplateIsFound()`**

_No docstring._

**`test_spoolWithExplicitFalseIsTemplateIsFound()`**

_No docstring._

**`test_templateSpoolIsExcluded()`**

_No docstring._

**`test_unknownCodeReturnsNone()`**

_No docstring._

**`test_emptyOrNoneCodeReturnsNoneWithoutQuerying()`**

_No docstring._

**`test_newestMatchWinsIfATagWasAssignedTwice()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_loadSpoolByRfidTagKey`

#### class `TestLoadSpoolByRfidTagKey`

Bases: `unittest.TestCase`

<details>
<summary>Methods (9)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_regularSpoolWithNullIsTemplateIsFound()`**

_No docstring._

**`test_spoolWithExplicitFalseIsTemplateIsFound()`**

_No docstring._

**`test_templateSpoolIsExcluded()`**

_No docstring._

**`test_unknownRfidTagKeyReturnsNone()`**

_No docstring._

**`test_emptyOrNoneRfidTagKeyReturnsNoneWithoutQuerying()`**

_No docstring._

**`test_newestMatchWinsOnCollision()`**

_No docstring._

**`test_codeFieldIsIndependentOfRfidTagKey()`**

_No docstring._

</details>

### `octoprint_SpoolManagerExtended.test.test_mqttcore`

Tests for the shared MQTT core (utils/mqttcore.py).

#### class `FakeMqtt`

OctoPrint-MQTT's helpers with a broker that keeps retained messages.

<details>
<summary>Methods (5)</summary>

**`publish(topic, payload, retained=None, qos=0, allow_queueing=False)`**

_No docstring._

**`subscribe(topic, callback, args=None, kwargs=None)`**

_No docstring._

**`deliver(topic, payload, retained=False)`**

_No docstring._

**`topics()`**

_No docstring._

**`clear()`**

_No docstring._

</details>

#### class `FakeManager`

<details>
<summary>Methods (1)</summary>

**`get_helpers(name, *helpers)`**

_No docstring._

</details>

#### class `Clock`

<details>
<summary>Methods (1)</summary>

**`advance(seconds)`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (40)</summary>

**`matches(pattern, topic)`**

MQTT wildcard match for subscriptions in tests.

**`identity(**fields)`**

_No docstring._

**`clock()`**

_No docstring._

**`mqtt()`**

_No docstring._

**`core(mqtt, clock)`**

_No docstring._

**`config(identity, objectId='a')`**

_No docstring._

**`settle(core, clock, desired=None, reliable=True)`**

Runs past the start delay; returns whether the plugin had to republish.

**`test_slugify(value, slug)`**

_No docstring._

**`test_clean_topic()`**

_No docstring._

**`test_coercion_never_raises()`**

_No docstring._

**`test_default_instance_name(monkeypatch)`**

_No docstring._

**`test_lwt_topic_follows_octoprint_mqtt()`**

_No docstring._

**`test_identity_topics()`**

_No docstring._

**`test_device_block()`**

_No docstring._

**`test_subscribes_birth_status_configs_and_the_last_will(core, mqtt)`**

_No docstring._

**`test_nothing_goes_out_before_the_start_delay(core, mqtt, clock)`**

_No docstring._

**`test_unchanged_configs_are_not_sent_again(core, mqtt, clock)`**

_No docstring._

**`test_an_offline_broker_at_start_gets_everything_later(core, mqtt, clock)`**

_No docstring._

**`test_an_outage_after_the_start_republishes_everything(core, mqtt, clock)`**

_No docstring._

**`test_nothing_is_published_before_the_start_delay(core, mqtt, clock)`**

_No docstring._

**`test_triggers_before_the_first_message_are_ignored(core, mqtt, clock)`**

_No docstring._

**`test_without_octoprint_mqtt_nothing_happens(clock)`**

_No docstring._

**`test_without_subscribe_publishing_still_works(mqtt, clock)`**

_No docstring._

**`test_home_assistant_birth_triggers_a_full_publish(core, mqtt, clock)`**

_No docstring._

**`test_only_the_retained_last_will_triggers(core, mqtt, clock)`**

_No docstring._

**`test_our_own_retained_status_triggers_only_after_a_reconnect(core, mqtt, clock)`**

_No docstring._

**`test_a_stale_config_on_the_broker_is_cleared_once(core, mqtt, clock)`**

_No docstring._

**`test_stale_configs_wait_until_the_plugin_knows_its_entities(core, mqtt, clock)`**

_No docstring._

**`test_a_removed_entity_is_cleared(core, mqtt, clock)`**

_No docstring._

**`test_a_changed_entity_is_sent_again(core, mqtt, clock)`**

_No docstring._

**`test_a_new_base_clears_the_old_topics(core, mqtt, clock)`**

_No docstring._

**`test_a_new_prefix_clears_the_old_configs_first(core, mqtt, clock)`**

_No docstring._

**`test_turning_discovery_off_removes_the_configs(core, mqtt, clock)`**

_No docstring._

**`test_turning_mqtt_off_clears_everything_and_stops(core, mqtt, clock)`**

_No docstring._

**`test_turning_retain_off_clears_the_retained_states(core, mqtt, clock)`**

_No docstring._

**`test_qos_and_retain_are_passed_on(core, mqtt, clock)`**

_No docstring._

**`test_an_unknown_qos_falls_back_to_zero(core, mqtt, clock)`**

_No docstring._

**`test_status_info(core, mqtt, clock)`**

_No docstring._

**`test_a_failing_publish_is_logged_once(core, mqtt, clock, caplog)`**

_No docstring._

**`test_shutdown_marks_the_instance_offline(core, mqtt, clock)`**

_No docstring._

</details>

## JavaScript

### `octoprint_SpoolManagerExtended/static/js/ComponentFactory.js`

Factory of the date, color and note editor components used by the spool dialogs.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `SpoolManagerExtendedComponentFactory(pluginId)`

Static factory methods adopted from mdziekon/OctoPrint-SpoolManager PR #11 (GH-10):
the component creators are stateless, so they live on SpoolManagerExtendedComponentFactory itself and the
constructor only delegates (prevents needless instantiation & coupling). The method
bodies are our own (extended color palette, translucent swatch, datetimepicker stub).

**Parameters**

- `pluginId` (string): Plugin identifier.

<details>
<summary>Members (3)</summary>

**`SpoolManagerExtendedComponentFactory.createDateTimePicker()`**

//////////////////////////////////////////////////////////////////////////////////////////////// DATETIME - PICKER
jQuery datetimepicker removal authored by @mdziekon, adopted via mdziekon/OctoPrint-SpoolManager PR #21.
The dialog uses native date/datetime-local inputs; this only provides the observables
the edit dialog binds against.

**`SpoolManagerExtendedComponentFactory.createColorPicker(elementId, initialColor)`**

/////////////////////////////////////////////////////////////////////////////////// COLOR - PICKER
Thin adapter over SPOOLMANAGER_COLOR_PICKER (see common/colorPicker.js), which replaced the
unmaintained pick-a-color widget. The component itself takes a container element, but the
callers here still identify their picker by id, so the lookup stays in one place.

The returned model is the same one the widget version returned - consumers only ever used
componentViewModel.selectedColor, and that observable now carries "#rrggbb" consistently
(pick-a-color stored the hex without the "#", hence the prefixing this used to do).

**`SpoolManagerExtendedComponentFactory.createNoteEditor(elementId)`**

Adopted from mdziekon/OctoPrint-SpoolManager PR #11 (GH-10): returns the raw Quill instance
(plus a getHtml helper) instead of a wrapper, so callers can use the full Quill API.

</details>

### `octoprint_SpoolManagerExtended/static/js/ResetSettingsUtilV3.js`

"Reset Settings" button of the plugin's settings page.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `SpoolManagerExtendedResetSettingsUtilV3(pluginSettings)`

Modernisation of this file (const over var, async/await, extracted settings-reset
helper, simplified jQuery selectors) and the idea of asking for confirmation before
resetting were adopted from mdziekon/OctoPrint-SpoolManager PR #19 (GH-18).

The implementation deliberately differs from that PR: his fork's backend exposes
"isResetSettingsEnabled" and "resetSettings" actions and persists the reset server-side,
whereas this fork only exposes "getDefaultSettings" and resets in-memory observables that
the user still has to save. The button-gating request from PR #19 is therefore omitted,
and the confirmation wording reflects the non-persistent semantics.

Trying to use OctoPrint's showConfirmationDialog() here instead of the PR's plain confirm()
does not work — see the comment at the reset button's click handler below.

**Parameters**

- `pluginSettings` (Object): The plugin's settings observables.

<details>
<summary>Members (2)</summary>

**`assignResetSettingsFeature(PLUGIN_ID_string, mapSettingsToViewModel_function)`**

Shows the button on this plugin's settings page and binds it: after asking, it fills
the defaults into the dialog; nothing is stored until the user saves.

**Parameters**

- `PLUGIN_ID_string` (string): Plugin identifier.
- `mapSettingsToViewModel_function` (Function): Applies the loaded defaults to the view model.

**`resetSettingsButtonFunction()`**

NOTE (from mdziekon/OctoPrint-SpoolManager PR #19, GH-18): PrintJobHistory uses the
same name ("resetSettingsButtonFunction") to check for event listener existence.
Eventually these two should live their separate lives and not depend on one another,
but for now the name is kept for compatibility's sake.

</details>

### `octoprint_SpoolManagerExtended/static/js/SpoolManager-APIClient.js`

REST client for the SpoolManagerExtended blueprint routes. Calls hand the answer to
`responseHandler`; URL helpers add the API key when the UI uses one.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `SpoolManagerExtendedAPIClient(pluginId, baseUrl)`

Builds the plugin's URLs and calls its blueprint routes.

**Parameters**

- `pluginId` (string): Plugin identifier.
- `baseUrl` (string): OctoPrint's base URL.

<details>
<summary>Members (53)</summary>

**`getExportUrl(exportType, databaseInUse)`**

URL to export all spools.

**Parameters**

- `exportType` (string): Export format.
- `databaseInUse` (string): Database to export from.

**Returns (string):** URL.

**`getInventoryReportUrl(tableQuery, databaseInUse, reportFormat)`**

URL of the inventory report for the table's filter.

**Parameters**

- `tableQuery` (Object): Filter of the table.
- `databaseInUse` (string): Database to report on.
- `reportFormat` (string): `pdf`, `xlsx` or `csv`.

**Returns (string):** URL.

**`getSampleCSVUrl()`**

URL of a sample CSV file with every column.

**`getDatabaseDumpExportUrl()`**

URL to export an SQL dump of the database.

**`getDatabaseBackupDownloadUrl(backupFileName)`**

URL to download a database backup.

**Parameters**

- `backupFileName` (string): Backup file name.

**Returns (string):** URL.

**`callCreateDatabaseBackup(responseHandler)`**

Creates a backup of the database in use.

**`callCreateImportBackup(responseHandler)`**

Creates a safety backup of the active database before an import (.db/.sql + best-effort .csv),
stored in the plugin data folder. Response: { mandatoryBackupFile, optionalBackupFiles: [...] }.
Download each via getDatabaseBackupDownloadUrl(name).

**`callImportDatabaseDump(file, importMode, responseHandler)`**

Imports an SQL dump.

**Parameters**

- `file` (File): Dump file.
- `importMode` (string): `append` or `replace`.
- `responseHandler` (function(Object)): Gets the answer.

**`callImportDatabaseFile(file, importMode, responseHandler)`**

Restores the local database from a `.db` file.

**Parameters**

- `file` (File): Database file.
- `importMode` (string): `append` or `replace`.
- `responseHandler` (function(Object)): Gets the answer.

**`callAdditionalSettings(responseHandler)`**

Loads settings values the settings dialog needs from the server.

**`loadDatabaseMetaData(responseHandler)`**

Loads spool counts and scheme versions of the databases.

**`testDatabaseConnection(databaseSettings, responseHandler)`**

Tests the connection to an external database.

**Parameters**

- `databaseSettings` (Object): Connection settings.
- `responseHandler` (function(Object)): Gets the answer.

**`callUpgradeDatabaseScheme(payload, responseHandler)`**

Upgrades the scheme of the database in use.

**`callMigrateFromLegacySpoolManager(payload, responseHandler)`**

Copies the chosen files of the original SpoolManager.

**`callLegacyDatabasePreview(responseHandler)`**

Loads a preview of the spools in the original SpoolManager database.

**`callLegacySettingsComparison(responseHandler)`**

Loads the settings of both plugins side by side.

**`callApplyLegacySettings(payload, responseHandler)`**

Adopts the chosen settings of the original SpoolManager.

**`callDismissLegacyMigration(responseHandler)`**

Hides the migration offer.

**`callUndoLegacyMigration(undoKind, responseHandler)`**

////////////////////////////////////////////////////// LEGACY migration: undo
undoKind is "database" or "settings" - each migration is reversible on its own

**`confirmDatabaseProblemMessage(responseHandler)`**

Confirms the database problem message.

**`callLoadSpoolsByQuery(tableQuery, responseHandler)`**

Loads one page of spools with the catalogs.

**Parameters**

- `tableQuery` (Object): Paging, sorting and filters of the table.
- `responseHandler` (function(Object)): Gets the answer.

**`callLoadSelectedSpools(responseHandler)`**

Loads the spools selected for the tools.

**`callLoadSpoolById(databaseId, responseHandler)`**

/////////////////////////////////////////////////////////////////////////////////////////////// LOAD Spool by Id
The response is passed on as well: a 404 (spool deleted) and a failed request both
arrive with an undefined body, and only the status tells them apart.

**`callLoadNextSpoolId(responseHandler)`**

Loads the database id the next new spool will get.

**`callSaveSpool(spoolItem, responseHandler)`**

Saves a spool.

**Parameters**

- `spoolItem` (Object): SpoolItem.
- `responseHandler` (function(Object)): Gets the answer.

**`callCreateSpool(spoolItem, responseHandler)`**

//////////////////////////////////////////////////////////////////////////////////////////////// CREATE Spool-Item
Unlike callSaveSpool this answers with the new database id, which the wizard needs to
write an NFC tag right after creating the spool.

**`testOctoScaleConnection(octoScaleUrl, responseHandler)`**

Checks an OctoScale address and its firmware.

**Parameters**

- `octoScaleUrl` (string): Address as entered.
- `responseHandler` (function(Object)): Gets the answer.

**`getOctoScaleFirmwareStatus(recheck, responseHandler)`**

Reports the cached firmware verdict without touching the device. recheck=true forces
a fresh probe, which is what the "Re-check" button in the settings uses after a
device was powered on or reflashed.

**`getOctoScaleWeight(responseHandler)`**

Reads the current weight from the OctoScale.

**`tareOctoScale(responseHandler)`**

Zeroes the OctoScale.

**`getOctoScaleTagKeyStatus(responseHandler)`**

Asks whether the tag on the reader carries a known spool key.

**`getOctoScaleNfcStatus(responseHandler)`**

Asks whether the NFC reader is ready and a tag is present.

**`writeOctoScaleTag(databaseId, responseHandler, force)`**

No tagFormat parameter anymore: the firmware picks the format from the tag actually
on the reader and reports which one it used via getOctoScaleWriteStatus below. This
call only starts the write (device answers 202) - it does not wait for the result.
`force` overrides the firmware's refusal to overwrite a tag it recognized as a
foreign vendor tag (it answers 409 otherwise). Only ever set after the user
explicitly confirmed - see foreignTagConfirmed in SpoolManager-OctoScale.js.

**`readOctoScaleTag(responseHandler)`**

Reads a vendor tag (Bambu, Anycubic, Elegoo, ...) currently on the reader and returns
the spool fields it describes:
{success, parsed, parserId, parserLabel, fields, uid, rfidTagKey,
matchedSpoolId, matchedSpoolDisplayName, matchedBy ("tagId" | "uid" | null),
uidMatchedSpoolId, uidMatchedSpoolDisplayName, match, diagnostics}
An OctoScale extended tag is matched by the spool id written on it first, its UID
second; uidMatchedSpoolId is set only when the two point at different spools.
Nothing is stored - the answer is a suggestion the user confirms in a dialog.
Synchronous from the caller's point of view but slow (the device may need a couple of
seconds), so only ever call this on an explicit user action, never from a poll.

**`getOctoScaleWriteStatus(responseHandler)`**

Polls the result of a write started via writeOctoScaleTag. Returns
{success, pending, done, ok, error, format, bytesWritten, droppedFields, warning}. Stop
polling once done=true - the device self-clears its status after being read once.

**`teachOctoScaleRfidTagKey(databaseId, uid, force, responseHandler)`**

Teaches a spool the rfidTagKey derived from a tag's UID - used to auto-resolve
OpenPrintTag tags after a write, since that format stores no database id on the tag
itself (see TagFormats.TAG_FORMAT_NFCV_OPENPRINTTAG). Never overwrites an existing,
different key or a key already claimed by another spool unless force=true; check
responseData.taught/.reason ("noUid"/"unchanged"/"existingKeyDiffers"/"collision"/
"taught") rather than only responseData.success, which is true even when nothing was
written (an expected outcome, not a request failure).

**`callDeleteSpool(databaseId, responseHandler)`**

Deletes a spool.

**Parameters**

- `databaseId` (number): Spool id.
- `responseHandler` (function(Object)): Gets the answer.

**`callSelectSpool(toolIndex, databaseId, commitCurrentSpoolValues, responseHandler)`**

Loads a spool into a tool, or removes it.

**`allowedToPrint(responseHandler)`**

Runs the print start checks for the selected job.

**`startPrintConfirmed(responseHandler)`**

Tells the server the print start was confirmed.

**`callDeleteDatabase(databaseType, databaseSettings, responseHandler)`**

Deletes a database.

**Parameters**

- `databaseType` (string): `local` or `external`.
- `databaseSettings` (Object): Connection settings.
- `responseHandler` (function(Object)): Gets the answer.

**`callCopyDatabase(databaseSettings, responseHandler)`**

Copies the local database into the external one.

**`getDownloadDatabaseUrl()`**

URL to download the local database file.

**`getSpoolmanDbVendors(responseHandler)`**

Loads the SpoolmanDB vendors.

**`getU1RfidStatus(responseHandler)`**

Detection-chain status of the Snapmaker U1 RFID reader (settings display).

**`testU1RfidConnection(responseHandler)`**

"Test connection" button - re-runs the chain and lists all channels.

**`getU1RfidUnknownTags(responseHandler)`**

Last unknown tag UIDs per channel, for the "adopt UID" button in the edit dialog.

**`getSpoolmanDbMaterials(vendor, responseHandler)`**

Loads the SpoolmanDB materials of a vendor.

**`getSpoolmanDbProducts(vendor, material, responseHandler)`**

Loads the SpoolmanDB products of a vendor and material.

**`refreshSpoolmanDb(responseHandler)`**

Downloads the SpoolmanDB data again.

**`getTigerTagIdsStatus(responseHandler)`**

Loads the state of the cached TigerTag id tables.

**`refreshTigerTagIds(responseHandler)`**

Downloads the TigerTag id tables again.

**`getTigerTagResolution(databaseId, responseHandler)`**

Loads how a spool maps onto TigerTag ids.

</details>

### `octoprint_SpoolManagerExtended/static/js/SpoolManager-AddSpoolWizard.js`

#### `SpoolManagerAddSpoolWizard()`

Add Spool Wizard: guided, step-by-step alternative to the edit dialog for creating a spool.

Reached through the dropdown next to "+ Add Spool"; the plain button still opens the classic
dialog. The wizard asks for the same fields, only one topic at a time, and offers the two
OctoScale steps (weigh the spool, write its NFC tag) when a device is configured.

It deliberately owns its own SpoolItem instead of sharing the edit dialog's: both dialogs can
be opened in the same session, and a shared item would leak half-entered wizard data into the
edit dialog (and vice versa).

That item is built with isEditable:false on purpose. The editable variant wires vendor,
material, labels and the color pickers to fixed DOM ids inside #spmx-spool-form (see SpoolItem):
a second editable item would hijack the edit dialog's widgets. The wizard therefore uses plain
inputs and composes the color value itself (see composeColor below).

Saving goes through POST /spool (callCreateSpool), not /saveSpool, because only that route
answers with the new database id - which the NFC step needs to put on the tag.

<details>
<summary>Members (24)</summary>

**`addColor()`**

Adds a color slot for a multi-color spool.

**`removeColor()`**

Removes the last color slot.

**`selectVendor(vendor)`**

Takes a vendor from the catalog suggestions.

**Parameters**

- `vendor` (string): Vendor name.

**`selectedWeightUnit()`**

Display unit for every weight shown in the wizard. pluginSettings is only assigned in
initBinding, so this has to tolerate null - hence the read through the helper rather than
a captured reference.

**`skipWeighing()`**

Leaves the weight step without a scale reading.

**`goNext()`**

Validates the current step and moves to the next one.

**`goBack()`**

Moves to the previous step.

**`applyMeasuredWeight()`**

A brand new spool on the scale reads as spool core + filament, which is exactly what
totalCombinedWeight means. (The equivalent backend conversion for spools already in use
lives in _applyMeasuredGrossWeight; the wizard only ever creates fresh spools.)

**`toggleWeighing()`**

Starts or stops the live OctoScale reading.

**`applyTemplateSpool(templateSpoolItem)`**

Prefill from a template spool. Everything that describes a *specific physical spool*
(ids, usage, dates) is dropped - only the product description is copied.

**`clearTemplateSelection()`**

Forgets the template spool the wizard was prefilled from.

**`applyReadTagValues()`**

Copies the values read off a vendor tag into the wizard, then moves on. Only ever on
an explicit click - the read result is a suggestion.

**`totalCombinedWeightChanged()`**

The backend stores totalWeight (filament only) and spoolWeight (empty core) separately,
while the wizard asks for the combined weight that a scale actually shows. Keep the
filament share in sync so the created spool has sensible values in every field.

**`reviewEntry(label, value)`**

One row of the review step.

**Parameters**

- `label` (string): Field label.
- `value` (any): Value to show.

**Returns (Object):** Row.

**`saveSpool()`**

Creates the spool and, with an OctoScale, moves on to writing its tag.

**`skipTagWriting()`**

Closes the wizard without writing a tag.

**`finishAfterTagWriting()`**

Closes the wizard once the tag is written.

**`initBinding(apiClient, pluginSettings)`**

Keeps the API client and the plugin settings.

**Parameters**

- `apiClient` (Object): SpoolManagerExtendedAPIClient.
- `pluginSettings` (Object): The plugin's settings observables.

**`afterBinding()`**

Nothing to do after binding; kept for the shared dialog interface.

**`updateCatalogs(allCatalogs)`**

Takes the vendor, material and color catalogs for the suggestions.

**Parameters**

- `allCatalogs` (Object): `materials`, `vendors` and `colors`.

**`updateTemplateSpools(templateSpoolItems)`**

Takes the template spools offered as a starting point.

**Parameters**

- `templateSpoolItems` (Object[]): Template SpoolItems.

**`showDialog(closeDialogHandler, u1RfidContext)`**

Opens the wizard at its first step.

**Parameters**

- `closeDialogHandler` (function(boolean)): Called on close; true when a spool was saved.
- `[u1RfidContext]` (Object): Snapmaker U1 channel and tag that started the wizard.

**`closeDialog(wasSaved)`**

Closes the wizard and stops the scale and reader polling.

**Parameters**

- `wasSaved` (boolean): Whether a spool was created.

**`cancelDialog()`**

Closes the wizard without saving.

</details>

### `octoprint_SpoolManagerExtended/static/js/SpoolManager-DatabaseConnectionProblemDialog.js`

Dialog shown when the database cannot be reached or read.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `SpoolManagerExtendedDatabaseConnectionProblemDialog()`

Explains a database connection problem reported by the server.

<details>
<summary>Members (4)</summary>

**`init(apiClient)`**

Keeps the API client for later calls.

**Parameters**

- `apiClient` (Object): SpoolManagerExtendedAPIClient.

**`isInitialized()`**

Whether init() has run.

**Returns (boolean):** True once initialized.

**`showDialog(problemResponseData, closeDialogHandler)`**

Opens the dialog unless it is shown already.

**Parameters**

- `problemResponseData` (Object): Problem description from the server.
- `closeDialogHandler` (Function): Called on close.

**`closeDialog()`**

Confirms the message and closes the dialog.

</details>

### `octoprint_SpoolManagerExtended/static/js/SpoolManager-EditSpoolDialog.js`

Spool edit dialog: fields in simple and full view, weight calculation, OctoScale
weighing and tags, Snapmaker U1 tags, templates, copy, delete and select for printing.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

<details>
<summary>Members (1)</summary>

**`init(element, valueAccessor, allBindings)`**

Binds a number input: marks typed or pasted garbage as invalid instead of letting it
vanish, and registers the field so Save stays blocked while it is invalid.

</details>

#### `SpoolManagerExtendedEditSpoolDialog()`

Edit dialog of one spool, also used to add a spool the classic way.

<details>
<summary>Members (66)</summary>

**`selectVendor(vendor)`**

Takes a vendor from the catalog suggestions.

**Parameters**

- `vendor` (string): Vendor name.

**`toggleSimpleMode()`**

Switches between the simple and the full view.

**`switchToFullViewFromWarning()`**

Warning-dialog actions

**`stayInSimpleViewFromWarning()`**

Closes the hidden fields warning and stays in the simple view.

**`toggleOctoScaleWeighing()`**

Starts or stops the live OctoScale reading.

**`applyMeasuredAsTotalWeight()`**

Uses the scale reading as the total weight (spool plus filament).

**`applyMeasuredAsRemainingWeight()`**

Mirrors _applyMeasuredGrossWeight() in api/SpoolManagerAPI.py - keep the two in step.
Two reasons this writes usedWeight rather than a "remaining" field:
- remainingWeight is derived: DatabaseManager.saveSpool() recomputes it as
totalWeight - usedWeight on every save, so a value assigned to it is discarded.
- the dialog's own auto-calculation only derives usage from remainingCombinedWeight while
drivenScope is FILAMENT. Computing usedWeight here works whatever scope the user picked,
and leaves their scope setting alone.

**`isU1RfidTagAssigned(entry)`**

Whether a Snapmaker U1 tag is the one assigned to this spool.

**Parameters**

- `entry` (Object): Unknown tag entry.

**Returns (boolean):** True when assigned.

**`refreshU1RfidUnknownTags()`**

Loads the unknown tags the Snapmaker U1 channels last saw.

**`applyU1RfidUid(entry)`**

Writes the derived rfidTagKey - what U1RfidManager actually matches on, since the
full UID differs between a Snapmaker spool's two physical tags (see
deriveRfidTagKey()'s PRELIMINARY collision note). `code` is left untouched: it's a
free-text field a spool may already carry its own, unrelated serial number in.

**`startTagWriting()`**

Starts watching the OctoScale reader to write this spool's tag.

**`startTagReading()`**

A new, unsaved spool has no database id to write, but reading a vendor tag to prefill
the form is still useful (previously only offered inside the Add Spool wizard). Starts
the same writer with no target id - canWrite() already requires targetDatabaseId() to
be set, so this session can only ever read, never write.

**`stopTagWriting()`**

Stops watching the reader.

**`applyReadTagValues()`**

Entry point bound in the template's "Use these values" button - routes to the
no-comparison-needed path for a new spool, or opens the field-by-field review dialog
for an existing one, where the target spool's current database values are known and
worth showing side by side.

**`selectAllReadTagFields()`**

Ticks every value read from the tag for import.

**`deselectAllReadTagFields()`**

Unticks every value read from the tag.

**`toggleAllReadTagFields()`**

Ticks or unticks every value read from the tag.

**`showReadTagImportDialog()`**

Opened from the "Use these values" click on an existing spool (see applyReadTagValues
above). Defaults the selection to exactly the rows that differ from the spool's
current values - matching a tag to a spool that's already correct should not require
unchecking a screenful of identical fields first.

**`closeReadTagImportDialog()`**

Closes the tag import dialog without importing.

**`applySelectedReadTagValues()`**

Writes only the checked rows into the form, then closes the dialog and discards the
read result the same way the direct-apply path does.

**`isDisplayNamePresent()`**

Mandatory-field rules live in SPOOLMANAGER_UTILS so the wizard applies exactly the same ones.

**`addColorClicked()`**

Adds a color slot (up to three).

**`removeColorClicked()`**

Removes the last color slot.

**`isColorNamePresent()`**

Whether the color name is filled in.

**`isTotalCombinedWeightPresent()`**

Whether the total weight is above zero.

**`isMaterialPresent()`**

Whether the material is filled in.

**`isVendorPresent()`**

Whether the vendor is filled in.

**`isDiameterPresent()`**

Whether the diameter is above zero.

**`initBinding(apiClient, pluginSettings, printerProfilesViewModel, printerStateViewModel)`**

Keeps the API client, the plugin settings and the printer view models, and sets up
the weight calculation.

**Parameters**

- `apiClient` (Object): SpoolManagerExtendedAPIClient.
- `pluginSettings` (Object): The plugin's settings observables.
- `printerProfilesViewModel` (Object): OctoPrint's printer profiles view model.
- `printerStateViewModel` (Object): OctoPrint's printer state view model.

**`writeTagWithConfirmation()`**

Resolves the pending overwrite question (if any) before writing, then writes.
Returns without writing if a modal had to be shown - writeTag() is called from
its onproceed instead, once the user actually confirms.

**`addition(a, b)`**

Sum of two numbers, for the weight calculation.

**`subtraction(a, b)`**

Difference of two numbers, for the weight calculation.

**`updateFilamentRemainingWithStates()`**

Remaining filament = initial filament - used.

**`updateFilamentRemainingWithScopes()`**

Remaining filament = remaining combined weight - empty spool.

**`updateFilamentUsedWithStates()`**

Used filament = initial filament - remaining.

**`updateFilamentInitialWithScopes()`**

Initial filament = initial combined weight - empty spool.

**`updateSpoolWithScopes()`**

Empty spool = initial combined weight - initial filament.

**`updateCombinedInitialWithScopes()`**

Initial combined weight = initial filament + empty spool.

**`updateCombinedRemainingWithScopes()`**

Remaining combined weight = remaining filament + empty spool.

**`convertAllUnits()`**

Converts every weight into its length and back, using density and diameter.

**`doUnitConversion(sourceKo, targetKo, converter)`**

Writes the converted value of one field into another unless that one is locked.

**Parameters**

- `sourceKo` (Function): Source observable.
- `targetKo` (Function): Target observable.
- `converter` (Function): convertToLength or convertToWeight.

**`updatePercentages(usedPercentageKo, remainPercentageKo, totalKo, usedKo)`**

Used and remaining share of the total, as whole percentages.

**Parameters**

- `usedPercentageKo` (Function): Target for the used share.
- `remainPercentageKo` (Function): Target for the remaining share.
- `totalKo` (Function): Total.
- `usedKo` (Function): Used.

**`safeUpdate(targetKo, calcFn, calcFnArguments)`**

Writes a calculated value into a field unless it is locked by the running update.

**Parameters**

- `targetKo` (Function): Target observable.
- `calcFn` (Function): addition or subtraction.
- `calcFnArguments` (Function[]): Observables of the operands.

**`areDensityAndDiameterValid()`**

Whether density and diameter allow converting weight and length.

**`convertToLength(weight, density, diameter)`**

Filament length for a weight.

**Parameters**

- `weight` (number): Grams.
- `density` (number): g/cm³.
- `diameter` (number): Millimetres.

**Returns (number):** Millimetres.

**`convertToWeight(length, density, diameter)`**

Filament weight for a length.

**Parameters**

- `length` (number): Millimetres.
- `density` (number): g/cm³.
- `diameter` (number): Millimetres.

**Returns (number):** Grams.

**`getLock(updatableEntity)`**

Takes the update lock of a field; false when it was already updated in this round.

**Parameters**

- `updatableEntity` (Function): Observable.

**Returns (boolean):** True when the field may be written.

**`resetLocksIf(condition)`**

Releases all update locks once the change that started the round is done.

**Parameters**

- `condition` (boolean): Whether this was the starting change.

**`amIRootChange(source)`**

Whether a change starts a new update round, and takes its lock.

**Parameters**

- `source` (Function): Changed observable.

**Returns (boolean):** True for the starting change.

**`afterBinding()`**

Nothing to do after binding; kept for the shared dialog interface.

**`createSpoolItemForTable(spoolData)`**

Read-only SpoolItem for the table.

**Parameters**

- `spoolData` (Object): Spool as sent by the server.

**Returns (Object):** SpoolItem.

**`updateCatalogs(allCatalogs)`**

Takes the vendor, material and color catalogs.

**Parameters**

- `allCatalogs` (Object): `materials`, `vendors` and `colors`.

**`updateTemplateSpools(templateSpoolsData)`**

Takes the template spools offered in the template selection.

**Parameters**

- `templateSpoolsData` (Object[]): Template spools from the server.

**`showDialog(spoolItem, closeDialogHandler, isLoadedInTool, u1RfidContext, options)`**

An existing spool is re-read from the database before the form is filled. The item
handed in comes from the table or the sidebar, which only refresh on events this
instance sees: a weight booked through another OctoPrint instance sharing the same
database (e.g. the one OctoScale reports to) left the table - and every dialog opened
from it - showing values the database no longer held.
`options.assignU1Tag` (an unknown-tag entry: {channel, uid, rfidTagKey, label}) opens
an existing spool with that tag already assigned in the form - used by the "Assign
to &lt;spool&gt;" button of the unknown-tag popup. Nothing is stored before Save.

**`copySpoolItem()`**

Opens a copy of this spool as a new spool.

**`copySpoolItemFromTemplate(spoolItem)`**

Fills the form from a template spool.

**Parameters**

- `spoolItem` (Object): Template SpoolItem.

**`refreshUnsavedChangesFlag()`**

Updates whether the form differs from what was loaded.

**`readTagWithCurrentSpool()`**

"Read tag" on the dialog: the tag is compared against the form, so the form has to
show the database's current state first. Sequential on purpose - the import dialog
that follows a successful read freezes its comparison rows when it opens.

**`saveSpoolItem(options)`**

options (all optional):
keepDialogOpen: true  -&gt; save without closing the dialog. Used by the "save, then
write the tag" path, which needs the dialog (and with it
the tag writer and its device polling) to stay alive.
onSaved: function     -&gt; called ONLY after the spool really reached the database.
Every early return below (validation, server rejection,
unresolved conflict) deliberately leaves it uncalled, so a
caller that chains an action onto the save cannot act on a
save that never happened.

**`deleteSpoolItem()`**

Deletes the spool after asking; not while it is loaded into a tool.

**`selectSpoolItemForPrintingOnTool(params)`**

Adapted from mdziekon/OctoPrint-SpoolManager PR #29 (GH-24): the "Select for printing" button now
passes the chosen tool explicitly instead of relying on a separate &lt;select&gt;.
Kept backwards-compatible: falls back to selectedForTool() when no toolIdx is supplied.

**`onDisplayNameFocus()`**

Template-combobox handlers (issue #48)

**`onDisplayNameBlur()`**

Hides the template combo box when the name field loses focus.

**Returns (boolean):** true, so the default handling goes on.

**`toggleTemplateCombo()`**

Shows or hides the template combo box next to the name.

**`selectTemplateFromCombo(spoolItem)`**

Fills the form from the template chosen in the combo box.

**Parameters**

- `spoolItem` (Object): Template SpoolItem.

**`selectAndCopyTemplateSpool()`**

Opens the template spool selection.

</details>

### `octoprint_SpoolManagerExtended/static/js/SpoolManager-ImportDialog.js`

Dialog that follows an import: progress, backups made and messages.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `SpoolManagerExtendedImportDialog()`

Status dialog of the CSV and database import.

<details>
<summary>Members (5)</summary>

**`init(apiClient)`**

Keeps the API client for later calls.

**Parameters**

- `apiClient` (Object): SpoolManagerExtendedAPIClient.

**`isInitialized()`**

Whether init() has run.

**Returns (boolean):** True once initialized.

**`showDialog(closeDialogHandler)`**

Opens the dialog while the import runs.

**Parameters**

- `closeDialogHandler` (function(boolean)): Called on close; true when the table should reload.

**`updateText(importData)`**

Shows a status update pushed by the server (`csvImportStatus`).

**Parameters**

- `importData` (Object): Status, line number, backup paths and messages.

**`closeDialog()`**

Closes the dialog and calls the close handler.

</details>

### `octoprint_SpoolManagerExtended/static/js/SpoolManager-OctoScale.js`

<details>
<summary>Members (4)</summary>

const **`OCTOSCALE_WEIGHT_POLL_INTERVAL_MS`**

Shared OctoScale helpers, used by both the Add Spool Wizard and the classic edit dialog.

Two independent pieces of state, deliberately kept apart because the two panels are opened
at different times and each has to stop its own polling:
  SpoolManagerOctoScaleWeighing - live weight readout + tare + "use this value"
  SpoolManagerOctoScaleTagWriter - NFC tag detection, overwrite warning, write + verify

Both poll through the plugin backend (see the /octoscale/* routes): the device serves plain
HTTP without CORS headers, so the browser cannot reach it directly.

Polling only runs while a panel is actually visible. Every start() is paired with a stop(),
and stop() is also called from the dialogs' hide handlers - a forgotten interval would keep
hitting the device (and the log) for as long as the browser tab stays open.

**`octoScaleAttachFirmwareVerdict(self)`**

Adds firmwareTooOld() to a viewmodel that has an apiClient, plus a refresh function to
call when the viewmodel becomes active. Shared by the weighing and tag-writer viewmodels
so both read one verdict from one place.

Only "tooOld" blocks: an unknown verdict (device unreachable, unreadable answer) leaves
everything enabled on purpose, so a device that was off when OctoPrint started does not
lock the user out with no way back. The backend gate fails open the same way - see
_getOctoScaleBaseUrlChecked in SpoolManagerAPI.py.

**`refreshFirmwareVerdict(recheck)`**

recheck=false reads the cached verdict and never waits on the device; recheck=true is
the explicit "ask it again" behind the Re-check buttons, which can take a few seconds
against a device that is still off.

**`recheckFirmware()`**

Asks the device for its firmware version again (the Re-check buttons).

</details>

#### `SpoolManagerOctoScaleWeighing(apiClient, pluginSettings)`

Live weight readout with tare and "use this value", polled through the plugin while
its panel is visible.

**Parameters**

- `apiClient` (Object): SpoolManagerExtendedAPIClient.
- `pluginSettings` (Object): The plugin's settings observables.

<details>
<summary>Members (11)</summary>

**`readWeight()`**

Reads one weight; a few failures in a row are tolerated before an error shows.

**`start()`**

Starts polling the weight.

**`stop()`**

Stops polling the weight.

**`toggle()`**

Starts or stops polling.

**`tare()`**

Zeroes the scale.

**`octoScaleTagDateText(tagValues, field)`**

The day and the time of day are two separate fields on the tag: the day has always been
there, the minute-of-day is optional and may be absent (older firmware, older tag, or a
value that never had a time). Missing or sentinel means midnight, which is exactly the
behaviour that existed before the field was introduced.

**`octoScaleNormalizeTagValue(rawValue, divisor)`**

The firmware's "extended" payload uses -1 (numbers) / "" (strings) as its "field not
present on this tag" sentinel (confirmed against main.cpp/pn5180nfc.h's SpoolTagData -
every numeric extended field is populated this way, including on weaker formats like
OpenSpool/OpenPrintTag that don't carry every field) - normalize that to null so those
fields read as "not set" instead of showing up as a spurious diff against -1.

**`octoScaleIsEmptyDiffValue(value)`**

Loosely-typed equality: the tag sends JSON numbers/strings, SpoolItem may hold either
depending on the field - normalize both sides before comparing so e.g. 195 vs "195" or
0.2 vs "0.2" don't show up as spurious diffs.
NaN counts as "not set": SpoolItem parses numeric fields with parseFloat(), so an empty
database value arrives as NaN - and diffed as a value it showed "(not set) -&gt; NaN g".

**`octoScaleIsShortenedCopy(tagValue, currentValue)`**

True when the tag holds the start of the spool's own text and nothing else - what a
format with a short text slot returns for a longer name.

**`octoScaleValuesDiffer(tagValue, currentValue, caseInsensitive)`**

Whether a tag value and the spool's value differ for the overwrite comparison.

**Parameters**

- `tagValue` (any): Value on the tag.
- `currentValue` (any): Value of the spool.
- `caseInsensitive` (boolean): Compare text without case.

**Returns (boolean):** True when they differ.

**`octoScaleFormatDiffValue(value, unit)`**

Plain-text rendering for a diff row's value: appends the unit if given and the value
is numeric, falls back to "(not set)" for null/empty so the diff never shows a blank cell.

</details>

#### `SpoolManagerOctoScaleTagWriter(apiClient, pluginSettings)`

NFC tag detection, overwrite warnings, vendor tag reading, writing and verifying.

**Parameters**

- `apiClient` (Object): SpoolManagerExtendedAPIClient.
- `pluginSettings` (Object): The plugin's settings observables.

<details>
<summary>Members (15)</summary>

**`checkTigerTagResolution()`**

Checks whether the spool's material, brand and diameter map onto TigerTag ids.

**`readNfcStatus()`**

Reads whether the reader is ready and which tag lies on it.

**`start(databaseId, spoolItem)`**

Starts watching the reader for a spool.

**Parameters**

- `databaseId` (number): Spool to write.
- `spoolItem` (Object): SpoolItem of that spool.

**`stopWriteStatusPolling()`**

Stops polling the result of a write.

**`stop()`**

Stops watching the reader and any write polling.

**`confirmOverwrite()`**

Confirms overwriting a tag that holds another spool.

**`confirmForeignTagOverwrite()`**

Confirms overwriting a manufacturer tag; refused while vendor tag writing is off.

**`readTag()`**

Reads the vendor tag on the reader and shows the spool fields it describes.

**`clearReadTagResult()`**

Clears the result of the last tag read.

**`isOpenPrintTagFormat(formatString)`**

A written tag's format is only ever teach-in relevant if it's an OpenPrintTag format -
extended/OpenSpool already carry the database id on the tag, so auto-writing rfidTagKey
for them would be surprising. Matched loosely (substring, case-insensitive) against
both the setting value ("openPrintTag") and the TagFormats id ("nfcvOpenPrintTag"),
since the exact string the firmware echoes back in /nfcwritestatus's "format" field
isn't guaranteed to match either spelling precisely.

**`isTigerTagFormat(formatString)`**

TigerTag is in the same boat as OpenPrintTag: the spec has no database id field (see
TagFormats.py's TigerTag section), so without this a spool written with TigerTag was
readable and correctly parsed, but never findable by scanning the tag again - the
OctoScale reader would report "not assigned to a spool" even though the write
succeeded, because nothing ever taught it the UID -&gt; databaseId mapping. Matched the
same loose way as isOpenPrintTagFormat, against the TagFormats id ("ntagTigerTag").

**`teachRfidTagKeyIfNeeded(statusData)`**

After a successful OpenPrintTag/TigerTag write, teaches the spool's rfidTagKey from
the tag's UID automatically (see POST /octoscale/teachRfidTagKey) - neither format's
tags carry a database id, so without this the user would have to copy the UID in by
hand. Prefers the UID of the tag actually written (statusData.uid, newer firmware);
falls back to the UID last seen on the reader via /octoscale/nfc otherwise. Never
blocks or delays writeSucceeded - this runs after the write is already reported done.

**`forceTeachRfidTagKey()`**

Re-attempts a teach-in that was blocked by an existing/conflicting rfidTagKey, this
time overriding it. Only meaningful after teachInResult() reports "existingKeyDiffers"
or "collision" - the UI offers this as an explicit "Assign anyway" action.

**`clearWriteOutcome()`**

Writes are async on the firmware: writeOctoScaleTag only starts the write (device
answers 202), the actual result is polled via getOctoScaleWriteStatus until "done".
Everything describing the outcome of one write attempt. Cleared both before a new
attempt and whenever an attempt fails: a failed write used to leave the *previous*
write's "verified", unsupported-fields and teach-in lines on screen underneath the
new error message, which read as if both had happened.

**`writeTag()`**

Writes the spool onto the tag on the reader and polls until it is written and verified.

</details>

### `octoprint_SpoolManagerExtended/static/js/SpoolManager-SpoolItem.js`

<details>
<summary>Members (4)</summary>

const **`MATERIALS_DENSITY_MAP`**

Note: depends on sources concatenation order as defined in __init__.py & performed by Octoprint.
If it ever fails because of architectural change in Octoprint,
consider moving these "imports" to a closure ensured to run after everything loads.

**`SpoolItem(spoolData, params)`**

One spool with an observable per field, shared by table, sidebar, edit dialog and wizard.

**Parameters**

- `spoolData` (Object): Spool as sent by the server.
- `params` (Object): `catalogs` for the vendor, material and color lists.

**`applyColorToEditor(colorValue)`**

pushes a stored color value into the picker widgets/flags

**`update(data, params)`**

Fills the observables from a server answer.

**Parameters**

- `data` (Object): Spool as sent by the server.
- `params` (Object): `catalogs`.

</details>

### `octoprint_SpoolManagerExtended/static/js/SpoolManager-SpoolSelectionTableComp.js`

Knockout component that lists spools for selection, with text, catalog and state filters.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `SpoolManagerExtendedSpoolSelectionTableComp()`

Spool selection list used by the sidebar and the template selection.

<details>
<summary>Members (4)</summary>

**`registerSpoolSelectionTableComp()`**

Registers the knockout component `spmx-select-spool-table`.

**`clearFilterSelectionQuery()`**

Clears the text filter.

**`sortSpoolArray(sortField, requestedSortOrder)`**

Sorts the spools by a field; the same field again flips the order.

**Parameters**

- `sortField` (string): Field name.
- `[requestedSortOrder]` (string): `ascending` or `descending`.

**`buildFilterLabel(filterLabelName)`**

Label of a catalog filter: `(all)` or how many entries are selected.

**Parameters**

- `filterLabelName` (string): `material`, `vendor` or `color`.

**Returns (string):** Label.

</details>

### `octoprint_SpoolManagerExtended/static/js/SpoolManager-mqtt.js`

Shared MQTT settings tab: topic preview, status line and the field adapter.
Keep this file identical in SpoolManagerExtended, TempETA and
MaintenanceManagerProPlus; only NAMESPACE differs. Pure functions run under
Node for the tests.

Author: Ajimaru
License: AGPLv3

<details>
<summary>Members (9)</summary>

**`slugify(value)`**

Same rules as slugify() in mqttcore.py.

**Parameters**

- `value` (any): Instance name or other text.

**Returns (string):** Lower case with `_` for everything else; `octoprint` when empty.

**`cleanTopic(value, fallback)`**

Same rules as cleanTopic() in mqttcore.py.

**Parameters**

- `value` (any): Topic as entered.
- `fallback` (string): Returned when nothing is left.

**Returns (string):** Topic without wildcards and outer slashes.

**`stateTopic(base, instance, append)`**

The plugin's topic root, with or without the instance name.

**Parameters**

- `base` (string): Base topic.
- `instance` (string): Instance name.
- `append` (boolean): Whether to append the instance name.

**Returns (string):** Topic.

**`topicList(base, instance, append, entries)`**

entries: [{suffix, note}]; suffix "" is the state topic itself.

**Parameters**

- `base` (string): Base topic.
- `instance` (string): Instance name.
- `append` (boolean): Whether to append the instance name.
- `entries` (Object[]): Topic suffixes with notes.

**Returns (Object[]):** `{topic, note}` for the topic preview.

**`deviceName(product, instance)`**

Same as Identity.device() in mqttcore.py.

**Parameters**

- `product` (string): Plugin name shown in Home Assistant.
- `instance` (string): Instance name.

**Returns (string):** Device name, e.g. `TempETA (workshop)`.

**`ageText(seconds, t)`**

Describe how long ago something happened.

**Parameters**

- `seconds` (number): Age in seconds.
- `t` (Function): gettext function.

**Returns (string):** "just now", "… s ago", "… min ago" or "… h ago"; empty for invalid input.

**`statusView(status, t)`**

Three badges: state "ok", "warn" or "off" plus a label and an optional detail.

**Parameters**

- `status` (?Object): Status from the plugin API, or null while loading.
- `t` (Function): gettext function.

**Returns (Object):** Badges `plugin`, `broker` and `ha`, each with `state` and `text`.

**`createSettings(ko, options)`**

Knockout adapter the shared tab template binds to.

**Parameters**

- `ko` (Object): Knockout.
- `options` (Object): Adapter options.
- `options.settings` (Function): The plugin's settings observables, or null before load.
- `options.keys` (Object): Setting name for each of KEYS.
- `options.topics` (Function): Returns `[{suffix, note}]` of the plugin's topics.
- `options.fetchStatus` (Function): Returns a promise of `{status, instancePlaceholder}`.
- `[options.available]` (Function): Returns false to disable the whole tab.
- `options.product` (string): Device name in Home Assistant, before the instance.
- `options.defaults` (Object): `{base, prefix}`.
- `options.interval` (Object): `{min, max, step}` of the publish interval.

**Returns (Object):** Computed fields and `refresh()` for the template.

**`refresh()`**

Load the MQTT status and the instance-name placeholder from the plugin.

</details>

### `octoprint_SpoolManagerExtended/static/js/SpoolManager.js`

View model of SpoolManagerExtended: spool table, sidebar, selection, settings page,
print start check, OctoScale and RFID settings, database and migration actions, and the
messages from the server.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `SpoolManagerExtendedViewModel(parameters)`

Spool table, sidebar, dialogs and the plugin's settings page.

**Parameters**

- `parameters` (Array): loginStateViewModel, settingsViewModel, printerStateViewModel, filesViewModel and printerProfilesViewModel.

<details>
<summary>Members (87)</summary>

**`showPrinterFileAnalysisStarted(path, size)`**

Shows the notice that a file on the printer is being analysed.

**Parameters**

- `path` (string): File path.
- `size` (number): File size in bytes.

**`hidePrinterFileAnalysisToast()`**

Removes the file analysis notice.

**`showPopUp(popupType, popupTitle, message, autoclose)`**

Typs: error
Thin delegate: the actual toast (including the dedupe logic) lives in common/dialogs.js
so that other files can raise the same kind of notification without a viewmodel reference.

**`reloadQRCodePreviewImage()`**

Reloads the QR code preview in the settings with the chosen colors.

**`generateQRCodeImageSourceAttribute(databaseId, spoolDisplayName, showHtmlView, withColors)`**

Generate HTML-Image Attributes for the QR-Code

**`resetDatabaseMessages()`**

Clears the database status messages in the settings.

**`handleDatabaseMetaDataResponse(metaDataResponse)`**

Shows spool counts, scheme versions and problems of the databases.

**Parameters**

- `metaDataResponse` (Object): Answer of the database routes.

**`buildDatabaseSettings()`**

The database settings from the dialog, to test or use them before saving.

**Returns (Object):** Database settings.

**`testDatabaseConnection()`**

Tests the external database settings from the dialog.

**`testOctoScaleConnection()`**

Tests the OctoScale address from the dialog.

**`refreshOctoScaleFirmwareStatus(recheck)`**

Reads the verdict the backend already holds. Called when the settings dialog
opens; recheck=true is the "Re-check" button, which is the way back for a device
that was switched on after OctoPrint had already started.

**`recheckOctoScaleFirmware()`**

Asks the OctoScale for its firmware version again.

**`octoScaleTagKeyStatusText(keyName)`**

Status text of a vendor tag key.

**Parameters**

- `keyName` (string): Key name.

**Returns (string):** Text.

**`octoScaleTagKeyStatusCss(keyName)`**

CSS class for the status of a vendor tag key.

**Parameters**

- `keyName` (string): Key name.

**Returns (string):** Class.

**`loadOctoScaleTagKeyStatus()`**

Loads which vendor tag keys are stored.

**`refreshSpoolmanDbStatus()`**

Loads the state of the cached SpoolmanDB data.

**`refreshSpoolmanDb()`**

Downloads the SpoolmanDB data again.

**`refreshTigerTagIdsStatus()`**

Loads the state of the cached TigerTag id tables.

**`refreshTigerTagIds()`**

Downloads the TigerTag id tables again.

**`deleteDatabaseAction(databaseType)`**

Deletes a database after asking.

**Parameters**

- `databaseType` (string): `local` or `external`.

**`copySpools()`**

Copies all spools from the internal into the external database after asking; replaces its data.

**`downloadBackupFile(url, downloadFileName)`**

Downloads a URL and resolves only when the browser received a non-empty file.
Rejects (so callers can abort) on HTTP error or an empty response body.
Shared by the scheme-upgrade flow and the pre-import backup flow.

**`runPreImportBackupThenImport(onReady, onError)`**

Creates the pre-import safety backup of the ACTIVE database and downloads it, then calls
onReady(). The MANDATORY backup (.db/.sql) must download successfully or the import is
aborted via onError(message). OPTIONAL backups (.csv) are best-effort: a failed optional
download is logged but does NOT block the import (browsers can throttle multiple
auto-downloads). See the createImportBackup route.

**`upgradeDatabaseSchemeAction()`**

Upgrades the database scheme after a backup.

**`selectAllLegacyFiles()`**

Ticks every file of the old SpoolManager to copy.

**`deselectAllLegacyFiles()`**

Unticks every file of the old SpoolManager.

**`toggleAllLegacyFiles()`**

Ticks or unticks every file of the old SpoolManager.

**`selectAllLegacySettings()`**

Ticks every setting of the old SpoolManager to adopt.

**`deselectAllLegacySettings()`**

Unticks every setting of the old SpoolManager.

**`toggleAllLegacySettings()`**

Ticks or unticks every setting of the old SpoolManager.

**`dismissLegacyMigrationAction()`**

"no thanks" from the banner. Anyone who was already running this plugin when it
was renamed still has a plugins.SpoolManager block, so there is genuinely
something migratable - they just do not want it, and saying so has to stick.

**`migrateFromLegacyAction()`**

Opens the database migration dialog with a preview of the old spools.

**`closeLegacyDatabaseDialog()`**

Closes the database migration dialog.

**`applySelectedLegacyFiles()`**

Copies the ticked files of the old SpoolManager.

**`showLegacySettingsDialog()`**

Opens the settings migration dialog with both plugins side by side.

**`closeLegacySettingsDialog()`**

Closes the settings migration dialog.

**`applySelectedLegacySettings()`**

Adopts the ticked settings of the old SpoolManager.

**`undoLegacyDatabaseAction()`**

undoKind is "database" or "settings" - the two migrations are undone separately,
each from the tab it was started in

**`undoLegacySettingsAction()`**

Undoes the last settings migration.

**`getDatabaseDumpExportUrl()`**

URL to export an SQL dump of the database.

**`sqlDumpFileChanged(data, event)`**

Takes the SQL dump file chosen for import.

**Parameters**

- `data` (any): Binding data.
- `event` (Event): Change event of the file input.

**`dbRestoreFileChanged(data, event)`**

Takes the `.db` file chosen for restore.

**Parameters**

- `data` (any): Binding data.
- `event` (Event): Change event of the file input.

**`performDBRestoreFromUpload()`**

Restores the local database from the chosen file after a safety backup.

**`performSQLImportFromUpload()`**

Imports the chosen SQL dump after a safety backup.

**`reloadStorageMetaData()`**

Reloads the database status of the Storage tab.

**`isWeightEstimated(spoolItem)`**

True when a spool's weight came from an RFID tag instead of a scale reading.
Drives the hint in the spool table; the marker lives in `labels` so no schema
change was needed.

**`loadU1RfidStatus()`**

Loads the Snapmaker U1 RFID detection status.

**`testU1RfidConnection()`**

Runs the Snapmaker U1 detection again and lists the channels.

**`activeDatabaseSpoolCount()`**

Spool count of the CURRENTLY ACTIVE database (for the replace-confirm dialog).

**`confirmReplaceIfNeeded(importMode)`**

Confirms a replace import (shows how many spools will be deleted).
Resolves with true when the import may proceed - non-replace modes resolve immediately.

**`performCSVImportFromUpload()`**

Imports the chosen CSV file after a safety backup.

**`checkExcludedFromTemplateCopy(fieldName)`**

template stuff

**`generateQRCodeTestLink()`**

QR-Code stuff

**`updateExtrusionValues(extrusionValuesArray)`**

Passes the extrusion per tool to OctoPrint's printer state.

**Parameters**

- `extrusionValuesArray` (Array): Extrusion per tool.

**`updateRequiredFilament(requiredFilament)`**

Shows what the selected job needs against the selected spools.

**Parameters**

- `requiredFilament` (Object): Result of the remaining check.

**`deselectSpoolForSidebar(toolIndex)`**

Removes the spool from a tool.

**Parameters**

- `toolIndex` (number): Tool.

**`updateAvailableSpoolSlots()`**

Resizes the sidebar spool slots to match the printer profile's extruder count.

**Returns (boolean):** True if empty slots were added.

**`loadCurrentSelectedSpoolsData(doneHandler)`**

fetch the current spool selection via the dedicated endpoint.
`doneHandler` is optional and fires once the slots have been filled, for callers
that need to read selectedSpoolsForSidebar() afterwards (e.g. the QR-Code path).

**`loadSpoolSelectorData()`**

fetch the full spool list for the sidebar select-spool dialog

**`loadSidebarSpoolWidgetsData()`**

load everything the sidebar widgets need; while the lazy selector setting is
active and the selector was never opened, the big selector query is skipped

**`selectedLengthUnit()`**

Display unit for lengths.

**`selectedWeightUnit()`**

Display unit for weights.

**`convertLengthForDisplay(rawMillimeter)`**

convert a raw value (mm resp. g) to the configured display unit; returns a number

**`convertWeightForDisplay(rawGram)`**

Grams in the display unit.

**Parameters**

- `rawGram` (number): Grams.

**Returns (number):** Converted value.

**`formatLengthForDisplay(rawMillimeter)`**

full "&lt;value&gt;&lt;unit&gt;" strings for direct display

**`formatWeightForDisplay(rawGram)`**

Weight with its display unit.

**Parameters**

- `rawGram` (number): Grams.

**Returns (string):** Text.

**`remainingText(spoolItem)`**

Remaining weight and length of a spool, such as `(587.5g, 196980mm)`.

**Parameters**

- `spoolItem` (Object): SpoolItem.

**Returns (string):** Text.

**`buildTooltipForSpoolItem(spoolItem, textPrefix, attribute, unit, textPrefix2, attribute2, unit2)`**

Tooltip with one or two attributes of a spool.

**`selectSpoolForSidebar(toolIndex, spoolItem)`**

Loads a spool into a tool.

**Parameters**

- `toolIndex` (number): Tool.
- `spoolItem` (Object): SpoolItem.

**`editSpoolFromSidebar(toolIndex, spoolItem)`**

Opens the edit dialog of a tool's spool.

**Parameters**

- `toolIndex` (number): Tool.
- `spoolItem` (Object): SpoolItem.

**`sidebarSelectSpoolFromDialog(spoolItem)`**

Loads the spool picked in the selection dialog into its tool.

**Parameters**

- `spoolItem` (Object): SpoolItem.

**`sidebarOpenSelectSpoolDialog(toolIndex, spoolItem)`**

Opens the spool selection for a tool.

**Parameters**

- `toolIndex` (number): Tool.
- `spoolItem` (Object): Spool loaded now.

**`addNewSpool()`**

Opens the classic edit dialog for a new spool.

**`addNewSpoolViaWizard()`**

Guided alternative to the dialog above, reached through the dropdown next to "+ Add Spool".

**`generateInventoryReport(reportFormat)`**

Downloads an inventory report (pdf/csv/xlsx) honoring the current tab filter/sort state.

**`initTableVisibilities()`**

Restores the table's visible columns from the browser storage.

**`handleNoteClick(event)`**

The whole table row opens the edit dialog, so a click on a link inside a note would
never reach the browser's default navigation. Stop it from bubbling up to the row
binding for anchors only - every other spot in the note cell keeps opening the dialog.
Returning true matters: Knockout suppresses the default action when a click handler
returns false, which would swallow the navigation we are trying to allow here.

**`showSpoolDialogAction(selectedSpoolItem)`**

Opens the edit dialog of a spool.

**Parameters**

- `selectedSpoolItem` (Object): SpoolItem.

**`api_getSelectedSpoolInformations()`**

////////////////////////////////////////////////////////////////////////////////////// PUBLIC VIEWMODEL - APIs
e.g. for CostEstaminator-Plugin

**`onBeforeBinding()`**

Registers the selection component, takes the plugin settings and sets up the table.

**`onAfterBinding()`**

Finishes the dialogs' binding and sets the database download link.

**`onSettingsShown()`**

Refreshes the MQTT, SpoolmanDB, TigerTag, storage and U1 status of the settings.

**`onSettingsBeforeSave()`**

Writes only the vendor tag keys the user typed in; empty fields keep the stored keys.

**`onDataUpdaterPluginMessage(plugin, data)`**

receive data from server

**`onTabChange(next)`**

Loads the table on the first visit when lazy loading is on.

**Parameters**

- `next` (string): Tab shown next.

**`onAfterTabChange()`**

Handles a QR code call: selects the spool named in the URL and reports the outcome.

**`calculateRemainingPercentage(spoolItem)`**

Width of the remaining bar and whether the spool runs low.

**Parameters**

- `spoolItem` (Object): SpoolItem.

**Returns ({width: number, isLow: boolean):** } Bar state.

</details>

### `octoprint_SpoolManagerExtended/static/js/TableItemHelper.js`

Paging, sorting, filtering and catalogs of the spool table.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `SpoolManagerExtendedTableItemHelper(loadItemsFunction, defaultPageSize, defaultSortColumn, defaultFilterName, storageKeyPrefix)`

Keeps the table state, stores it per browser and asks for the matching items whenever it
changes.

**Parameters**

- `loadItemsFunction` (Function): Called with the query and the observables for the items and the counts, which it fills.
- `defaultPageSize` (number): Rows per page.
- `defaultSortColumn` (string): Column sorted by.
- `defaultFilterName` (string): Result filter.
- `storageKeyPrefix` (string): Prefix of the browser storage keys.

<details>
<summary>Members (14)</summary>

**`buildTableQuery()`**

Builds the query object describing the current sort/filter state.
Reused by the table loader and by external consumers (e.g. inventory report export).

**`reloadItems()`**

Loads the items for the current query again.

**`enableLoadingAndReload()`**

first SpoolManager-tab show with lazy table loading: allow loads and fetch now

**`clearFilterTextQuery()`**

Clears the text filter and reloads.

**`updateCatalogs(catalogs)`**

Replaces the material, vendor and color catalogs and keeps the filters selecting all of them.

**Parameters**

- `catalogs` (Object): `materials`, `vendors` and `colors`.

**`changeSortOrder(newSortColumn)`**

Sorts by a column; the same column again flips the order.

**Parameters**

- `newSortColumn` (string): Column name.

**`sortOrderLabel(sortColumn)`**

Label of the sort order next to a column.

**Parameters**

- `sortColumn` (string): Column name.

**Returns (string):** Label, empty for other columns.

**`changeFilter(newFilterName)`**

Sets the result filter and reloads from the first page.

**Parameters**

- `newFilterName` (string): Filter name.

**`toggleFilter(newFilterName)`**

Switches a state filter on or off; `noTemplates` and `onlyTemplates` exclude each other.

**Parameters**

- `newFilterName` (string): `hideEmptySpools`, `hideInactiveSpools`, `noTemplates` or `onlyTemplates`.

**`isFilterSelected(filterName)`**

Whether a filter is active.

**Parameters**

- `filterName` (string): Filter name.

**Returns (boolean):** True when selected.

**`buildFilterLabel(filterLabelName)`**

Label of a catalog filter: `(all)` or how many entries are selected.

**Parameters**

- `filterLabelName` (string): `material`, `vendor` or `color`.

**Returns (string):** Label.

**`changePage(newPage)`**

Shows a page of the table.

**Parameters**

- `newPage` (number): Page number, from 0.

**`prevPage()`**

Shows the previous page.

**`nextPage()`**

Shows the next page.

</details>

### `octoprint_SpoolManagerExtended/static/js/common/colorPicker.js`

Defined without specifier to be globally accessible

<details>
<summary>Members (2)</summary>

**`create(container, options)`**

Creates a picker inside the given container.

**Parameters**

- `container` (HTMLElement|jQuery|string): element (or selector) the picker is rendered into
- `[options]` (Object): { initialColor: "#rrggbb" }

**Returns (Object):** { selectedColor: ko.observable, destroy: function }

**`destroy()`**

Removes the picker, its document handlers and the color subscription.

</details>

### `octoprint_SpoolManagerExtended/static/js/common/constants.js`

Defined without specifier to be globally accessible

### `octoprint_SpoolManagerExtended/static/js/common/dialogs.js`

Defined without specifier to be globally accessible

<details>
<summary>Members (9)</summary>

**`escapeHtml(value)`**

Bootstrap 2 renders the message as HTML - escape anything that comes from spool data.

**`stripHtmlTags(value)`**

Strips HTML tags for plain-text contexts (confirm(), notification titles).
Loops until the result stops changing: a single pass lets a crafted input
re-form a tag out of the leftovers, e.g. "&lt;&lt;a&gt;script&gt;" -&gt; "&lt;script&gt;".

**`buildHtmlList(items)`**

Builds an &lt;ul&gt; from an array of already-escaped (or trusted) strings.
Used for the "these tools/spools are affected" enumerations that previously
were "\n- " joined plain text.

**`_confirmationDialog(options)`**

Internal: wraps showConfirmationDialog in a promise.
Resolves with the pressed proceed-button index, or null when cancelled/dismissed.
Never rejects, so call sites do not need a .catch().

**`confirm(options)`**

Yes/no confirmation.

**Returns (Promise&lt;Boolean&gt;):** true when the user proceeded

**`confirmDanger(options)`**

Confirmation for destructive actions (delete, replace, reset). Same as confirm(),
but the proceed button is rendered in red.

**Returns (Promise&lt;Boolean&gt;):** true when the user proceeded

**`choose(options)`**

Confirmation with multiple proceed buttons (`proceed` is an array of labels).

**Returns (Promise&lt;Number|null&gt;):** index of the pressed button, null when cancelled

**`notify(options)`**

Replacement for alert(): a non-blocking PNotify toast.

Dedupes identical toasts by tagging them with a slug built from title+message - otherwise
repeated validation errors stack up. Logic moved here from SpoolManager.showPopUp().

**Parameters**

- `options` (Object): {title, message, type: "info"|"success"|"error", autoclose}

**`notifyWithActions(options)`**

Sticky notification carrying action buttons. Used where the user has to choose
what happens next (e.g. an unknown RFID tag: create a spool, edit one, or ignore)
and nothing may open on its own - the triggering event is pushed to *every*
connected browser, so auto-opening a dialog would pop it up on all of them.

buttons: [{text, addClass, onClick}]. Returns the PNotify instance, or null when a
notification with the same identity is already on screen (prevents stacking when
several channels report in quick succession).

</details>

### `octoprint_SpoolManagerExtended/static/js/common/utils.js`

Shared helpers of SpoolManagerExtended: filters, colors, mandatory fields, weight units,
note links and vendor tag data. Defined without specifier to be globally accessible as
`SPOOLMANAGER_UTILS`.

<details>
<summary>Members (37)</summary>

**`getDateFromAttribute(data, attributeName)`**

Returns only the date part ("DD.MM.YYYY") of a "DD.MM.YYYY HH:mm" observable attribute

**`roundWithPrecision(value, precision)`**

**Parameters**

- `value` (Number)
- `precision` (Number)

**`filterCounterText(counter)`**

Display text of a filter counter: the translated "all" or the number.

**Parameters**

- `counter` (string|number): Result of buildFilterSelectionsCounter().

**Returns (string|number):** Text for the filter label.

**`databaseCountText(count)`**

Text of the spool total shown next to the table.

**Parameters**

- `count` (number): Number of spools in the database.

**Returns (string):** Localized text.

**`selectAllIntoFilter(allKo, selectedKo, idMapper)`**

Replaces a filter's selection array with every entry of its catalog, mapped through
idMapper when the selection stores something other than the raw catalog entry (colors
are selected by colorId, materials/vendors by their plain value - pass idMapper only
for colors). Written as a single selectedKo(...) call so KO fires one change
notification, unlike the old push()+valueHasMutated() color branch that fired twice.
Adopted from mdziekon PR #15 (handleSelectAll*), generalized into one function.

**`buildShowAllForFilterKo(allKo, selectedKo, idMapper)`**

Builds the two-way "select/deselect all" computed for a catalog filter. read() reuses
buildFilterSelectionsCounter() so the checkbox can never disagree with the counter label
next to it (upstream's read() instead compares selectedKo().length === allKo().length,
which false-positives when e.g. a renamed color keeps the count equal but the actual
entries differ). write() replaces the whole selection via selectAllIntoFilter() when
checked, or clears it.

The throttle:1 is required: the checked: binding re-reads the computed immediately after
its own write(), and without throttling KO can re-evaluate mid-write and snap the
checkbox back to its previous state.
Adopted from mdziekon PR #15 (showAll*ForFilter computed).

**`parseSpoolColor(colorValue)`**

Splits a stored color value into its parts. The persisted format is one of
"rainbow", "transparent", "transparent:#hex[;#hex...]" or "#hex[;#hex...]".
Shared by the edit dialog's color pickers and the wizard's single picker so both
agree on what a stored value means.

**`composeSpoolColor(parts)`**

Inverse of parseSpoolColor: builds the value that gets persisted in the "color" field.

**`titleCaseColorName(name)`**

Capitalizes the first letter of each word. Used to make tinycolor's lowercase CSS color
names (e.g. "cornflowerblue") match the Title Case names SpoolmanDB delivers, so the same
color doesn't show up twice (once per casing) in the color filter's distinct list.

**`colorNameForSpoolColor(colorValue)`**

Derives the color name to suggest for a stored color value. Returns null when there is no
sensible suggestion, in which case callers must leave the existing name alone.

Shared by the edit dialog, the wizard and SpoolItem.update() so that picking a color leads
to the same name everywhere.

**`isDisplayNamePresent(spoolItem)`**

Whether the display name is filled in.

**`isColorNamePresent(spoolItem)`**

Whether the color name is filled in.

**`isTotalCombinedWeightPresent(spoolItem)`**

Whether the total weight (spool plus filament) is above zero.

**`isMaterialPresent(spoolItem)`**

Whether the material is filled in.

Mandatory since 2026-08-25, mirroring the server-side check added to
SpoolManagerAPI.py's _updateSpoolModelFromJSONData: requested by the OctoScale
firmware team after a TigerTag write failed for a spool missing material/vendor -
TigerTag's firmware only accepts a write when material/brand/diameter (plus the
fixed type/measureUnit) all resolve, and a filament tag without a material is
barely meaningful anyway. Enforced here, where the user is already filling in the
form, rather than as special-case handling on the firmware side.

**`isVendorPresent(spoolItem)`**

Whether the vendor is filled in.

**`isDiameterPresent(spoolItem)`**

Whether the diameter is above zero.

**`areMandatorySpoolFieldsPresent(spoolItem)`**

Whether every field needed to save a spool is filled in.

**Parameters**

- `spoolItem` (Object): SpoolItem.

**Returns (boolean):** True when the spool can be saved.

**`selectedWeightUnit(pluginSettings)`**

pluginSettings may still be null while a dialog is constructed but not yet bound, and an
unknown unit from a hand-edited config must not produce NaN, so both fall back to grams.

**`convertWeightForDisplay(rawGram, unit)`**

Grams in a display unit, rounded to its decimals.

**Parameters**

- `rawGram` ((number|string)): Weight in grams.
- `unit` (string): Display unit.

**Returns ((number|string)):** Converted value, the input when it is not a number.

**`formatWeightForDisplay(rawGram, pluginSettings)`**

"1234.5 g" / "1.234 kg" - with a space, unlike the older copy in SpoolManager.js

**`makeWeightDisplayKo(baseKo, unitFunction)`**

Two-way computed over a base observable holding grams: read() divides into the display unit,
write() multiplies back. Bind inputs to this, never to the base observable, and keep writing
the base observable programmatically (OctoScale, template copy) - those writes bypass write()
and stay exact, since knockout only calls it on an actual user change.

**`normalizeMaterialKey(materialName)`**

Normalizes a material display name to a MATERIALS_DENSITY_MAPPING key:
"Flexible (TPU)" -&gt; "FLEXIBLE_TPU", "PC/ABS" -&gt; "PC_ABS", "PLA+" -&gt; "PLA_PLUS"

**`normalizeLinkUrl(url)`**

Quill 2 lets a scheme-less link like "web.de" through unchanged: its sanitize() probes the
value by assigning it to a throwaway &lt;a&gt;, and the browser resolves that against the current
page - so the scheme it inspects is OctoPrint's own "http", the protocol whitelist passes,
and the raw "web.de" ends up in the href. On click the browser resolves relatively again
and lands on http://&lt;octoprint&gt;/web.de instead of the site the user meant.
A spool note never has a sensible relative target, so a value without a scheme is treated
as an external host.

**`repairNoteDeltaLinks(delta)`**

Repairs link attributes in a stored Quill delta before it is loaded into the editor.
setContents() writes the stored attributes straight into the document without running them
through the Link blot's sanitize(), so a note saved before the normalisation landed would
keep its scheme-less href and still open relative to the OctoPrint page.

**`noteTextToHtml(noteText)`**

Plain note text as HTML: escaped, line breaks kept.

**`repairNoteHtmlLinks(noteHtml)`**

Repairs stored note markup before it reaches the "html:" binding in the spool table:
scheme-less hrefs get https://, and every link is forced to open in a new tab. Quill sets
target/rel when it creates a link, but notes written by older versions may carry neither,
and an in-place navigation would tear down the whole OctoPrint UI.

**`intToHexColor(value)`**

16737792 -&gt; "#FF6600"

**`buildColorValue(metadata)`**

Builds the SpoolManager color code ("#RRGGBB" or ";"-separated for multi-color)
out of the tag's RGB_1..RGB_5 fields. COLOR_NUMS says how many are meaningful.

**`buildMaterial(metadata)`**

Material label from MAIN_TYPE (+ SUB_TYPE when it adds information).

**`buildVendor(metadata)`**

Vendor name from the tag metadata, or null.

**`applyToSpoolItem(spoolItem, metadata, uid, rfidTagKey, options)`**

Applies tag metadata onto a spool item (wizard's spoolItemForCreation or the edit
dialog's spoolItemForEditing). Only writes fields the tag actually carries and
never clears an existing value - this is a suggestion, not a takeover.

`rfidTagKey` is the stable matching key derived by the backend
(U1RfidManager.deriveRfidTagKey(): last 4 hex chars of a 4-byte UID, the whole UID
of a 7/8-byte one) and passed through
from the u1RfidUnknownTag push / getUnknownTags() response - NOT recomputed here,
so there is exactly one place that owns the derivation rule.

`options.applyColor` receives the composed color code, because the two dialogs
drive their color pickers differently.

**`applyTagFieldsToSpoolItem(spoolItem, fields, uid, rfidTagKey, options)`**

Applies vendor tag fields (from POST /octoscale/readTag) onto a spool item.

Sibling of applyToSpoolItem above, and deliberately not a rewrite of it: that one
takes the Snapmaker U1's own metadata keys (HOTEND_MAX_TEMP, RGB_1, ...), this one
takes the flat camelCase field names the backend already speaks - the same names
_buildFullSpoolPayload() writes to a tag. Same "suggestion, not a takeover" rule:
only fields the tag actually carries are written, nothing is ever cleared.

**`applySelectedTagFieldsToSpoolItem(spoolItem, fields, selectedKeys, uid, rfidTagKey, options)`**

Field-by-field variant of applyTagFieldsToSpoolItem above, for the "which values do
you want to import" checkbox dialog on an existing spool: only keys present in
selectedKeys (a plain object/array-like of {key: true}, or an array of key strings)
are written, everything else on the tag is left alone even though it was read.

Deliberately a separate function rather than a selectedKeys parameter bolted onto
applyTagFieldsToSpoolItem: that one's "suggestion, not a takeover" semantics
(dropping null/empty tag values silently) is exactly right for the no-selection wizard
flow, but would make an unchecked box indistinguishable from a tag that simply didn't
carry that field - the selection has to be checked *before* falling back to "tag
didn't have it", not folded into the same condition.

**`buildColorName(colorValue)`**

Best-effort color name for a composed color code. Prefers the exact CSS name,
otherwise falls back to the nearest basic hue so the mandatory field is never left
empty (and never keeps a stale name from a previous wizard run).

**`approximateColorName(hexColor)`**

Rough hue/lightness classification for hex values CSS has no name for. Returns
lowercase names; buildColorName() Title Cases the result to match
colorNameForSpoolColor()'s convention.

**`describeTag(metadata)`**

Short human readable summary of a detected tag, for the popup text.

</details>
