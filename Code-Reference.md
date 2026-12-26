# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`e87bb55`](https://github.com/Ajimaru/OctoPrint-SpoolManagerExtended/commit/e87bb55ccea08d5337309f12d1b0fec96ddfd36c)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_SpoolManagerExtended.DatabaseManager`](#octoprint_spoolmanagerextendeddatabasemanager) · [`octoprint_SpoolManagerExtended.MqttManager`](#octoprint_spoolmanagerextendedmqttmanager) · [`octoprint_SpoolManagerExtended.PrinterUploadAnalysis`](#octoprint_spoolmanagerextendedprinteruploadanalysis) · [`octoprint_SpoolManagerExtended.U1RfidManager`](#octoprint_spoolmanagerextendedu1rfidmanager) · [`octoprint_SpoolManagerExtended.WrappedLoggingHandler`](#octoprint_spoolmanagerextendedwrappedlogginghandler) · [`octoprint_SpoolManagerExtended`](#octoprint_spoolmanagerextended) · [`octoprint_SpoolManagerExtended.api.SpoolManagerAPI`](#octoprint_spoolmanagerextendedapispoolmanagerapi) · [`octoprint_SpoolManagerExtended.api.Transformer`](#octoprint_spoolmanagerextendedapitransformer) · [`octoprint_SpoolManagerExtended.api`](#octoprint_spoolmanagerextendedapi) · [`octoprint_SpoolManagerExtended.common.CSVExportImporter`](#octoprint_spoolmanagerextendedcommoncsvexportimporter) · [`octoprint_SpoolManagerExtended.common.ErrorMessages`](#octoprint_spoolmanagerextendedcommonerrormessages) · [`octoprint_SpoolManagerExtended.common.EventBusKeys`](#octoprint_spoolmanagerextendedcommoneventbuskeys) · [`octoprint_SpoolManagerExtended.common.FilamentDatabaseService`](#octoprint_spoolmanagerextendedcommonfilamentdatabaseservice) · [`octoprint_SpoolManagerExtended.common.FilamentTagBinary`](#octoprint_spoolmanagerextendedcommonfilamenttagbinary) · [`octoprint_SpoolManagerExtended.common.FilamentTagConstants`](#octoprint_spoolmanagerextendedcommonfilamenttagconstants) · [`octoprint_SpoolManagerExtended.common.FilamentTagKeys`](#octoprint_spoolmanagerextendedcommonfilamenttagkeys) · [`octoprint_SpoolManagerExtended.common.FilamentTagModel`](#octoprint_spoolmanagerextendedcommonfilamenttagmodel) · [`octoprint_SpoolManagerExtended.common.FilamentTagNdef`](#octoprint_spoolmanagerextendedcommonfilamenttagndef) · [`octoprint_SpoolManagerExtended.common.FilamentTagParsers`](#octoprint_spoolmanagerextendedcommonfilamenttagparsers) · [`octoprint_SpoolManagerExtended.common.FilamentTagReader`](#octoprint_spoolmanagerextendedcommonfilamenttagreader) · [`octoprint_SpoolManagerExtended.common.FilamentTagToSpool`](#octoprint_spoolmanagerextendedcommonfilamenttagtospool) · [`octoprint_SpoolManagerExtended.common.InventoryReport`](#octoprint_spoolmanagerextendedcommoninventoryreport) · [`octoprint_SpoolManagerExtended.common.NoteSanitizer`](#octoprint_spoolmanagerextendedcommonnotesanitizer) · [`octoprint_SpoolManagerExtended.common.OctoScaleFirmware`](#octoprint_spoolmanagerextendedcommonoctoscalefirmware) · [`octoprint_SpoolManagerExtended.common.OctoScaleUrl`](#octoprint_spoolmanagerextendedcommonoctoscaleurl) · [`octoprint_SpoolManagerExtended.common.OctoScaleWeight`](#octoprint_spoolmanagerextendedcommonoctoscaleweight) · [`octoprint_SpoolManagerExtended.common.OpenPrintTag`](#octoprint_spoolmanagerextendedcommonopenprinttag) · [`octoprint_SpoolManagerExtended.common.RfidKeyCollision`](#octoprint_spoolmanagerextendedcommonrfidkeycollision) · [`octoprint_SpoolManagerExtended.common.RfidTeachIn`](#octoprint_spoolmanagerextendedcommonrfidteachin) · [`octoprint_SpoolManagerExtended.common.SettingsKeys`](#octoprint_spoolmanagerextendedcommonsettingskeys) · [`octoprint_SpoolManagerExtended.common.StringUtils`](#octoprint_spoolmanagerextendedcommonstringutils) · [`octoprint_SpoolManagerExtended.common.TagFormats`](#octoprint_spoolmanagerextendedcommontagformats) · [`octoprint_SpoolManagerExtended.common.TigerTagIdService`](#octoprint_spoolmanagerextendedcommontigertagidservice) · [`octoprint_SpoolManagerExtended.common.UnverifiableSpoolId`](#octoprint_spoolmanagerextendedcommonunverifiablespoolid) · [`octoprint_SpoolManagerExtended.common`](#octoprint_spoolmanagerextendedcommon) · [`octoprint_SpoolManagerExtended.models.BaseModel`](#octoprint_spoolmanagerextendedmodelsbasemodel) · [`octoprint_SpoolManagerExtended.models.PluginMetaDataModel`](#octoprint_spoolmanagerextendedmodelspluginmetadatamodel) · [`octoprint_SpoolManagerExtended.models.SpoolModel`](#octoprint_spoolmanagerextendedmodelsspoolmodel) · [`octoprint_SpoolManagerExtended.models`](#octoprint_spoolmanagerextendedmodels) · [`octoprint_SpoolManagerExtended.mqttcore`](#octoprint_spoolmanagerextendedmqttcore) · [`octoprint_SpoolManagerExtended.newodometer`](#octoprint_spoolmanagerextendednewodometer)

**JavaScript:** [`octoprint_SpoolManagerExtended/static/js/ComponentFactory.js`](#octoprint_spoolmanagerextendedstaticjscomponentfactoryjs) · [`octoprint_SpoolManagerExtended/static/js/ResetSettingsUtilV3.js`](#octoprint_spoolmanagerextendedstaticjsresetsettingsutilv3js) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager-APIClient.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanager-apiclientjs) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager-AddSpoolWizard.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanager-addspoolwizardjs) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager-DatabaseConnectionProblemDialog.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanager-databaseconnectionproblemdialogjs) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager-EditSpoolDialog.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanager-editspooldialogjs) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager-ImportDialog.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanager-importdialogjs) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager-OctoScale.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanager-octoscalejs) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager-SpoolItem.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanager-spoolitemjs) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager-SpoolSelectionTableComp.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanager-spoolselectiontablecompjs) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager-mqtt.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanager-mqttjs) · [`octoprint_SpoolManagerExtended/static/js/SpoolManager.js`](#octoprint_spoolmanagerextendedstaticjsspoolmanagerjs) · [`octoprint_SpoolManagerExtended/static/js/TableItemHelper.js`](#octoprint_spoolmanagerextendedstaticjstableitemhelperjs) · [`octoprint_SpoolManagerExtended/static/js/common/colorPicker.js`](#octoprint_spoolmanagerextendedstaticjscommoncolorpickerjs) · [`octoprint_SpoolManagerExtended/static/js/common/constants.js`](#octoprint_spoolmanagerextendedstaticjscommonconstantsjs) · [`octoprint_SpoolManagerExtended/static/js/common/dialogs.js`](#octoprint_spoolmanagerextendedstaticjscommondialogsjs) · [`octoprint_SpoolManagerExtended/static/js/common/utils.js`](#octoprint_spoolmanagerextendedstaticjscommonutilsjs) · [`octoprint_SpoolManagerExtended/static/js/settings_help.js`](#octoprint_spoolmanagerextendedstaticjssettings_helpjs)

## Python

### `octoprint_SpoolManagerExtended.DatabaseManager`

Database access of the plugin: local SQLite or external MySQL.

#### class `DatabaseManager`

Open the spool database, upgrade its schema and run all spool queries.

<details>
<summary>Methods (45)</summary>

**`readSchemeVersion(databaseSettings)`**

Return the schema version of the given database, or None if unreadable.

_staticmethod_ **`buildDefaultDatabaseFileLocation(pluginDataBaseFolder)`**

Return the default path of the local database file.

**`initDatabase(databaseSettings, sendMessageToClient)`**

Open the database and create or upgrade its schema.

**Parameters**

- `databaseSettings`: Connection settings.
- `sendMessageToClient`: Callback that shows messages in the UI.

**`assignNewDatabaseSettings(databaseSettings)`**

Use new database settings; they apply on the next connect.

**`getDatabaseSettings()`**

Return a copy of the database settings, or None.

**`getLocalDatabaseSettings()`**

Return a copy of the settings pointing to the local SQLite database.

**`isActiveDatabase(databaseSettings)`**

Return whether the settings point to the database in use.

**`testDatabaseConnection(databaseSettings=None)`**

Try to connect with the given settings and return any error.

**`getCurrentErrorMessageDict()`**

Return the current database error message, or None.

**`connectoToDatabase(withMetaCheck=False, sendErrorPopUp=True)`**

Connect to the database, optionally checking its metadata.

**Returns:** Whether the connection succeeded.

**`closeDatabase()`**

Close the database connection.

**`isConnected()`**

Return whether the database is connected.

**`isSchemeUpgradeNeeded()`**

Return whether the database schema needs an upgrade.

**`recheckSchemeUpgradeNeeded(withReusedConnection=False)`**

Read the schema version again and update the upgrade flag.

**`showSQLLogging(enabled)`**

Switch the logging of peewee's SQL statements on or off.

**`backupDatabaseFile(databaseSettings=None)`**

Copy the local database file to the backup folder; not for external ones.

**`readLocalDatabaseSnapshot()`**

Return a consistent copy of the local database file, or None.

**`reCreateDatabase(databaseSettings=None)`**

Drop all tables and create them again.

**`insertSpools(spoolModels, databaseSettings, onProgress=None)`**

Insert spools with their ids into the given database.

**`copySpoolData(databaseSettings=None)`**

Copy all local spools into the external database, replacing what is there.

**`restoreFromSQLiteFile(uploadedDbPath, mode)`**

Replace the local spools with those of an uploaded SQLite file.

**Returns:** A dict with ``success``, ``importedSpoolCount`` and ``errorMessage``.

**`exportMySQLDatabaseDump()`**

Return a dump of the external MySQL database, if one is in use.

**`createLocalDatabaseBackup()`**

Back up the local SQLite database file.

**Returns:** A dict with ``success``, ``backupFilePath`` and ``errorMessage``.

**`upgradeExternalDatabaseScheme(createBackupFile=True, useExternal=None)`**

Upgrade the schema of the local or external database on user request.

An external database needs a dump backup first; a local one a file copy.

**`importMySQLDatabaseDump(dumpText, importMode)`**

Run the statements of a dump against the external MySQL database.

**`loadDatabaseMetaInformations(databaseSettings=None)`**

Return metadata of the local and external database: schema and spool count.

**`loadFirstSingleSpool(withReusedConnection=False)`**

Return the first spool.

**`loadSpool(databaseId, withReusedConnection=False)`**

Return a spool by id, or None.

**`loadSpoolByCode(code, withReusedConnection=False)`**

Return the spool with the given code (such as an RFID tag UID), or None.

**`loadSpoolByRfidTagKey(rfidTagKey, withReusedConnection=False)`**

Return the newest spool with the given RFID tag key, or None.

**`loadOwnWriteSpoolByRfidTagKey(rfidTagKey, withReusedConnection=False)`**

Return the spool whose tag key the plugin taught in after writing the tag.

Only spools with the source ``ownWrite`` count; returns None if there is none.

**`markRfidTagKeySource(databaseId, rfidTagKey, rfidTagKeySource, withReusedConnection=False)`**

Record where a spool's RFID tag key came from, without a spool version bump.

**`countSpoolsByRfidTagKey(rfidTagKey, withReusedConnection=False)`**

Return the number of spools with the given RFID tag key.

**`loadSpoolTemplates(withReusedConnection=False)`**

Return the spools marked as templates.

**`getMaxSpoolDatabaseId(withReusedConnection=False)`**

Return the highest spool id, or None if there are no spools.

**`loadAllSpoolsByQuery(tableQuery=None, withReusedConnection=False, databaseSettings=None)`**

Return the spools matching the table query (filter, sort and page).

**`saveSpool(spoolModel, withReusedConnection=False, suppressConflictMessage=False)`**

Insert or update a spool, detecting concurrent edits by its version.

The outcome is available afterwards from ``getLastSaveOutcome``.

**`getLastSaveOutcome()`**

Return the outcome of this thread's last ``saveSpool`` call.

**`countSpoolsByQuery(tableQuery=None, withReusedConnection=False)`**

Return the number of spools matching the table query filters.

**`countAllSpools(withReusedConnection=False)`**

Return the number of spools.

**`loadCatalogVendors(withReusedConnection=False)`**

Return the vendors used by the spools.

**`loadCatalogMaterials(withReusedConnection=False)`**

Return the materials used by the spools.

**`loadCatalogLabels(tableQuery, withReusedConnection=False)`**

Return the labels used by the spools.

**`loadCatalogColors(withReusedConnection=False)`**

Return the colors and color names used by the spools.

**`deleteSpool(databaseId, withReusedConnection=False)`**

Delete a spool.

**Returns:** The id of the deleted spool, or None on failure.

</details>

### `octoprint_SpoolManagerExtended.MqttManager`

Publish the selected spool per tool via MQTT, with optional Home Assistant
discovery. Read-only: the plugin takes no commands over MQTT.

#### class `MqttManager`

Publish the selected spools and their state via OctoPrint-MQTT.

<details>
<summary>Methods (14)</summary>

**`isOperational()`**

Return whether OctoPrint-MQTT is available and publishing is enabled.

**`isMqttPluginAvailable()`**

Return whether the OctoPrint-MQTT plugin is available.

**`instanceName()`**

Return the configured MQTT instance name, or the default.

**`ensureInstanceName()`**

Store the default instance name once, so topics survive a later rename.

**`identity()`**

Return the MQTT identity (topics, instance name) built from the settings.

**`initialize()`**

Takes the OctoPrint-MQTT helpers and subscribes; call from initialize().

**`reconfigure()`**

Takes changed settings; the next tick moves the topics.

**`shutdown()`**

Stop the timer and publishing.

**`statusInfo()`**

Return the MQTT connection status for the settings dialog.

**`desiredConfigs(identity)`**

Config topic to JSON payload of every entity; empty while discovery is off.

**`publishToolState(toolIndex, eventPayload, force=False)`**

Publishes a tool's state; within the minimum interval only the latest waits.

**`publishAllStates(force=False)`**

Publish the state of every tool's spool.

**`handleEvent(eventKey, eventPayload)`**

Publish the changed spool after selection or weight events.

**`tick()`**

Runs once a second: keeps the broker in step and sends held-back states.

</details>

### `octoprint_SpoolManagerExtended.PrinterUploadAnalysis`

Remember the filament use of G-code files uploaded to a printer's own storage.

#### class `TeeStream`

Bases: `io.RawIOBase`

Passes a stream through unchanged and writes a copy of everything read from it to
`copyFile`. `onEnd(complete)` is called exactly once: with True when the source ran
dry, with False when the stream was closed before that.

<details>
<summary>Methods (3)</summary>

**`readable()`**

Return True: the stream can be read.

**`readinto(buffer)`**

Read into ``buffer`` and write a copy of the data to the copy file.

**Returns:** The number of bytes read; 0 at the end of the source.

**`close()`**

Close the source and end the copy as incomplete, if not ended yet.

</details>

#### class `PrinterUploadAnalysis`

Remembers the filament usage of gcode files uploaded to a printer's own storage, for
printers that cannot hand such a file back later - a serial printer's SD card: the
serial connector has no download for it. The upload passes through OctoPrint, so a
copy is taken on the way in (wrapUpload), run through the odometer in the background
once FILE_ADDED says the file went to printer storage (onFileAdded), and the result is
kept per file on the printer (filamentFor), across restarts.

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
<summary>Methods (9)</summary>

**`set_g90_extruder(flag)`**

Set whether G90/G91 switch the extruder too, for the analyses from now on.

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

Forget the analysis of a file removed from the printer.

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

Use the Snapmaker U1 as RFID reader: match the tags it reports to spools.

#### class `U1RfidManager`

Follow the Snapmaker U1's RFID reports via Moonraker and select matching spools.

<details>
<summary>Methods (9)</summary>

**`initialize()`**

Start the background connection, if websocket-client is installed.

**`shutdown()`**

Stop the background connection.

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

Return whether the printer reports RFID filament detection.

**`isOperational()`**

Return whether U1 RFID support is enabled and supported.

**`getStatus()`**

Return the connection chain and per-channel tag state for the settings.

**`getUnknownTags()`**

Return the tags read per channel that match no spool.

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

Logging handler that forwards records to another logger (SQL logging).

#### class `WrappedLoggingHandler`

Bases: `StreamHandler`

Stream handler that logs every record as debug message to a wrapped logger.

<details>
<summary>Methods (1)</summary>

**`emit(record)`**

Log the formatted record to the wrapped logger at debug level.

</details>

### `octoprint_SpoolManagerExtended`

OctoPrint-SpoolManagerExtended: manage filament spools and track their use.

Keeps spools in a database, books the filament each print uses, warns before a
print without enough filament and reads or writes spool RFID/NFC tags.

#### class `SpoolmanagerPlugin`

Bases: `SpoolManagerAPI`, `octoprint.plugin.SimpleApiPlugin`, `octoprint.plugin.SettingsPlugin`, `octoprint.plugin.AssetPlugin`, `octoprint.plugin.TemplatePlugin`, `octoprint.plugin.StartupPlugin`, `octoprint.plugin.ShutdownPlugin`, `octoprint.plugin.EventHandlerPlugin`

OctoPrint plugin that manages filament spools.

<details>
<summary>Methods (27)</summary>

**`initialize()`**

Set up the database, odometer, tag services and managers after injection.

**`checkRemainingFilament(forToolIndex=None, shouldWarn=True)`**

Checks if all spools or single spool includes enough filament :param forToolIndex
check only for the provided toolIndex :return: see @param shouldWarn: can be set
to 'False' if warnings should not be sent to the user

**`set_temp_offsets(toolIndex, spoolModel)`**

Apply the temperature offsets of a spool to its tool, bed and enclosure.

**Parameters**

- `toolIndex`: Tool index.
- `spoolModel`: Selected spool.

**`clear_temp_offsets()`**

Reset the temperature offsets a spool applied to its tool, bed and
enclosure.

**`commitOdometerData(printStatus=None, printDuration=None)`**

Book the filament used by the print to the selected spools.

Uses the sliced lengths when they are plausible, else the measured extrusion.

**Parameters**

- `printStatus`: Final print status.
- `printDuration`: Print duration in seconds.

**`api_getSelectedSpoolInformations()`**

Returns the current extruded filament for each tool

**Returns:** array of spoolData-object ....

**`api_getExtrusionAmount()`**

Returns the current extruded filament for each tool

**Returns:** array of ....

**`api_getLastPrintJobUsage()`**

Returns a per-tool filament usage/cost snapshot of the most recently booked print
job (success, failed or canceled - never a pause), taken inside
commitOdometerData() before the odometer reset. Covers both odometer-tracked and
sliced-metadata-fallback usage, so external consumers don't lose usage to either
the odometer reset race or the fallback being invisible on
api_getExtrusionAmount(). Returns None if no print has been booked yet in this
session.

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
job on a Moonraker printer is read per extruder from Moonraker (the connector
files every job under tool0, see _getFilamentFromMoonraker), and other
printer-storage files are read from the file on the printer. :return: dict, or
None when nothing is known

**`on_after_startup()`**

Announce the selected spools and start the managers after startup.

**`on_shutdown()`**

Stop the U1 RFID and MQTT managers.

**`get_sorting_key(context=None)`**

Shut down before OctoPrint-MQTT, so the offline status still goes out.

**`on_filePreprocessor(path, file_object, links=None, printer_profile=None, allow_overwrite=True, *args, **kwargs)`**

File preprocessor hook: analyse uploads to the printer for filament use.

**Returns:** The file object, wrapped for the analysis where applicable.

**`on_sentGCodeHook(comm_instance, phase, cmd, cmd_type, gcode, *args, **kwargs)`**

G-code sent hook: feed the command to the filament odometer.

**`on_receivedGCodeHook(comm_instance, line, *args, **kwargs)`**

G-code received hook: track the SD print progress from status reports.

**Returns:** The unchanged line.

**`on_event(event, payload)`**

Track prints, clients and files from OctoPrint events.

**`get_settings_restricted_paths()`**

Restrict the database password and the tag keys in the settings to admins.

**`on_settings_save(data)`**

Save the settings and apply changed offsets, database and MQTT settings.

**`is_api_protected()`**

Restrict the simple API to logged-in users.

**`on_api_get(request)`**

Return the default settings or additional settings values; requires settings
permission.

**`get_settings_defaults()`**

Return the default plugin settings.

**`get_template_configs()`**

Register the plugin's tab, settings and sidebar templates.

**`get_template_vars()`**

Expose the plugin version to the settings header.

**`is_template_autoescaped()`**

Enable autoescaping for the plugin's templates.

**`get_assets()`**

Return the plugin's JavaScript and CSS assets.

**`get_update_information()`**

Provide the softwareupdate check configuration for this plugin.

**`register_custom_events(*args, **kwargs)`**

Register the plugin's custom events.

</details>

### `octoprint_SpoolManagerExtended.api.SpoolManagerAPI`

Blueprint API mixin: spools, selection, database, import/export, OctoScale,
RFID/NFC tags, QR codes and the legacy migration.

#### class `SpoolManagerAPI`

Bases: `octoprint.plugin.BlueprintPlugin`

Blueprint routes of the plugin, mixed into the plugin class.

<details>
<summary>Methods (65)</summary>

**`is_blueprint_csrf_protected()`**

Enable CSRF protection for the blueprint routes.

**`spoolmanDbVendors()`**

Route: `GET /spoolmanDbVendors`

Return the vendors of the SpoolmanDB filament database.

**`spoolmanDbMaterials()`**

Route: `GET /spoolmanDbMaterials`

Return the materials of a vendor in the SpoolmanDB filament database.

**`spoolmanDbProducts()`**

Route: `GET /spoolmanDbProducts`

Return the products of a vendor and material in the SpoolmanDB database.

**`spoolmanDbRefresh()`**

Route: `POST /spoolmanDbRefresh`

Download the SpoolmanDB filament database again.

**`tigerTagIdsStatus()`**

Route: `GET /tigerTagIdsStatus`

Return the status of the cached TigerTag id lists.

**`tigerTagIdsRefresh()`**

Route: `POST /tigerTagIdsRefresh`

Download the TigerTag id lists again.

**`loadSelectedSpools()`**

Return the spool models selected per tool, None for tools without a spool.

**`sampleCSV()`**

Route: `GET /sampleCSV`

Download a sample CSV file for the spool import.

**`allowed_to_print()`**

Route: `GET /allowedToPrint`

Check whether the print may start with the selected spools.

Reports tools without a spool, too little filament, spools on unused tools and
selection reminders, so the UI can warn before the print starts.

**`start_print_confirmed()`**

Route: `GET /startPrintConfirmed`

Apply the temperature offsets of the selected spools once the start is
confirmed.

**`select_spool()`**

Route: `PUT /selectSpool`

Select a spool for a tool, or clear the tool's selection.

**`getSpoolById(databaseId)`**

Route: `GET /spool/<int:databaseId>`

Return a spool by database id; 404 if it does not exist.

**`getSpoolByCode(code)`**

Route: `GET /spool/byCode/<string:code>`

Return a spool by its code or RFID tag key; 404 if none matches.

**`updateMeasuredWeight(databaseId)`**

Route: `PUT /spool/<int:databaseId>/measuredWeight`

Set the measured weight of a spool and update its remaining filament.

**`createSpool()`**

Route: `POST /spool`

Create a spool from the request body.

**`invalidateOctoScaleFirmwareCache()`**

Forget the cached OctoScale firmware check.

**`getOctoScaleFirmwareVerdict(baseUrl, forceRecheck=False)`**

Return whether the OctoScale firmware is supported, cached unless rechecked.

**`testOctoScaleConnection()`**

Route: `PUT /octoscale/testConnection`

Test the connection to an OctoScale at the given or configured URL.

**`getOctoScaleFirmwareStatus()`**

Route: `GET /octoscale/firmwareStatus`

Return the OctoScale firmware status; \`\`recheck\`\` forces a new
check.

**`getOctoScaleWeight()`**

Route: `GET /octoscale/weight`

Return the current weight measured by the OctoScale.

**`tareOctoScale()`**

Route: `POST /octoscale/tare`

Tare the OctoScale.

**`getOctoScaleNfcStatus()`**

Route: `GET /octoscale/nfc`

Return the NFC reader status of the OctoScale.

**`writeOctoScaleTag()`**

Route: `POST /octoscale/writeTag`

Write a spool's data to the NFC tag on the OctoScale.

**`getOctoScaleWriteStatus()`**

Route: `GET /octoscale/writeStatus`

Return the status of a running OctoScale tag write.

**`getOctoScaleTagKeyStatus()`**

Route: `GET /octoscale/tagKeyStatus`

Return which RFID tag keys are configured for the OctoScale.

**`readOctoScaleTag()`**

Route: `POST /octoscale/readTag`

Read the NFC tag on the OctoScale and match it to a spool.

**`teachOctoScaleRfidTagKey()`**

Route: `POST /octoscale/teachRfidTagKey`

Assign the RFID tag key read by the OctoScale to a spool.

**`getOpenPrintTagPayload(databaseId)`**

Route: `GET /spool/<int:databaseId>/openPrintTagPayload`

Return the OpenPrintTag payload of a spool.

**`getTigerTagResolution(databaseId)`**

Route: `GET /spool/<int:databaseId>/tigerTagResolution`

Return how the spool's data map to TigerTag ids.

**`getU1RfidStatus()`**

Route: `GET /u1Rfid/status`

Return the status of the Snapmaker U1 RFID integration.

**`testU1RfidConnection()`**

Route: `POST /u1Rfid/test`

Test the connection to the Snapmaker U1 RFID readers.

**`getU1RfidUnknownTags()`**

Route: `GET /u1Rfid/unknownTags`

Return the RFID tags the U1 read that match no spool.

**`selectSpoolForTool(toolIndex, databaseId, source='request')`**

Select a spool for a tool and send the change to the clients.

**Parameters**

- `databaseId`: Id of the spool, or None to clear the tool.
- `toolIndex`: Tool index.

**`selectSpoolByQRCode(databaseId)`**

Route: `GET /selectSpoolByQRCode/<string:databaseId>`

Select the spool of a scanned QR code and redirect to the plugin page.

**`generateSpoolQRCode(databaseId)`**

Route: `GET /generateQRCode/<string:databaseId>`

Return the QR code image of a spool.

**`generateSpoolQRCodeHTMLView(databaseId)`**

Route: `GET /generateQRCodeView/<string:databaseId>`

Return an HTML page with the QR code of a spool, for printing.

**`importSpoolData()`**

Route: `POST /importCSV`

Import spools from an uploaded CSV file.

**`downloadDatabase()`**

Route: `GET /downloadDatabase`

Download a consistent snapshot of the local SQLite database.

**`createDatabaseBackup()`**

Route: `PUT /createDatabaseBackup`

Create a backup of the local database.

**`downloadDatabaseBackup()`**

Route: `GET /downloadDatabaseBackup`

Download a database backup file.

**`createImportBackup()`**

Route: `PUT /createImportBackup`

Back up the database before an import.

**`exportDatabaseDump()`**

Route: `GET /exportDatabaseDump`

Download a dump of the external MySQL database.

**`importDatabaseDump()`**

Route: `POST /importDatabaseDump`

Import a dump into the external MySQL database.

**`importDatabaseFile()`**

Route: `POST /importDatabaseFile`

Replace the local SQLite database with an uploaded file.

**`deleteDatabase(databaseType)`**

Route: `POST /deleteDatabase/<string:databaseType>`

Delete all data by recreating the local or external database.

**Parameters**

- `databaseType`: \`\`local\`\` or \`\`external\`\`.

**`copyDatabase()`**

Route: `POST /copyDatabase`

Copy the spool data to the database given in the request.

**`loadDatabaseMetaData()`**

Route: `GET /loadDatabaseMetaData`

Return the database metadata such as schema version and spool count.

**`getDatabaseInfo()`**

Route: `GET /databaseInfo`

Return whether an external database is in use and its identity.

**`upgradeDatabaseScheme()`**

Route: `PUT /upgradeDatabaseScheme`

Upgrade the database schema to the current version.

**`migrateFromLegacySpoolManager()`**

Route: `PUT /migrateFromLegacySpoolManager`

Adopt the data of a previous SpoolManager install, on user request only.

**`legacyDatabasePreview()`**

Route: `GET /legacyDatabasePreview`

Return what the previous SpoolManager install holds.

**`legacySettingsComparison()`**

Route: `GET /legacySettingsComparison`

Compare the previous SpoolManager settings with the current ones.

**`applyLegacySettings()`**

Route: `PUT /applyLegacySettings`

Apply the selected settings of the previous SpoolManager install.

**`dismissLegacyMigration()`**

Route: `PUT /dismissLegacyMigration`

Stop offering the migration from the previous SpoolManager.

**`undoLegacyMigration(undoKind)`**

Route: `PUT /undoLegacyMigration/<string:undoKind>`

Undo the legacy migration of the database or the settings.

**Parameters**

- `undoKind`: \`\`database\`\` or \`\`settings\`\`.

**`testDatabaseConnection()`**

Route: `PUT /testDatabaseConnection`

Test the given database connection settings.

**`confirmDatabaseConnectionProblem()`**

Route: `PUT /confirmDatabaseProblemMessage`

Remember that the user saw the database connection problem.

**`exportSpoolsData(exportType)`**

Route: `GET /exportSpools/<string:exportType>`

Export all spools as file.

**Parameters**

- `exportType`: Export format such as \`\`CSV\`\`.

**`exportInventoryReport()`**

Route: `GET /exportInventoryReport`

Download the spool inventory report as PDF, CSV or XLSX (``format``).

**`loadAllSpoolsByQuery()`**

Route: `GET /loadSpoolsByQuery`

Return a page of spools matching the filter and sort query parameters.

**`getSelectedSpools()`**

Route: `GET /loadSelectedSpools`

Return the spools selected per tool.

**`loadNextSpoolId()`**

Route: `GET /nextSpoolId`

Return the id the next new spool will get.

**`saveSpool()`**

Route: `PUT /saveSpool`

Validate and save a spool from the request body.

**`deleteSpool(databaseId)`**

Route: `DELETE /deleteSpool/<int:databaseId>`

Delete a spool.

**Parameters**

- `databaseId`: Id of the spool.

</details>

### `octoprint_SpoolManagerExtended.api.Transformer`

Convert spool models to JSON-ready dicts for the UI.

#### Functions

<details>
<summary>Functions (3)</summary>

**`calculateRemainingWeight(usedWeight, totalWeight)`**

Return total minus used weight, or None if either is missing or no number.

**`transformSpoolModelToDict(spoolModel)`**

Return a spool model as JSON-ready dict with formatted dates and weights.

**`transformAllSpoolModelsToDict(allSpoolModels)`**

Return a list of spool models as JSON-ready dicts.

</details>

### `octoprint_SpoolManagerExtended.api`

Blueprint API of the plugin and the JSON transformations it uses.

### `octoprint_SpoolManagerExtended.common.CSVExportImporter`

Export spools to CSV and import them back.

#### class `CSVColumn`

A CSV column: model field, label, description and its formatter/parser.

<details>
<summary>Methods (2)</summary>

**`getCSV(spoolModel)`**

Return the column value of a spool as CSV text.

**`parseAndAssignFieldValue(fieldValue, printJobModel, errorCollection, lineNumber)`**

Parse a CSV value and assign it to the spool; errors go to the collection.

</details>

#### class `DefaultCSVFormattorParser`

Formatter/parser for plain text fields.

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

Return the field of a spool as CSV text, or "-" if it is missing.

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, printJobModel, errorCollection, lineNumber)`**

Parse a CSV value and set the field of the spool.

Parse errors are added to ``errorCollection`` with the line number.

</details>

#### class `DateTimeCSVFormattorParser`

Formatter/parser for date and time fields.

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

Return the field of a spool as CSV text, or "-" if it is missing.

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, printJobModel, errorCollection, lineNumber)`**

Parse a CSV value and set the field of the spool.

Parse errors are added to ``errorCollection`` with the line number.

</details>

#### class `NumberCSVFormattorParser`

Formatter/parser for number fields.

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

Return the field of a spool as CSV text, or "-" if it is missing.

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, spoolModel, errorCollection, lineNumber)`**

Parse a CSV value and set the field of the spool.

Parse errors are added to ``errorCollection`` with the line number.

</details>

#### Functions

<details>
<summary>Functions (3)</summary>

**`transform2CSV(allJobs)`**

Return the given spools as CSV text, header line first.

**`parseCSV(csvFile4Import, updateParsingStatus, errorCollection, logger, deleteAfterParsing=True)`**

Parse a CSV file into spool models.

**Parameters**

- `csvFile4Import`: Path of the CSV file.
- `updateParsingStatus`: Callback that reports the progress.
- `errorCollection`: List that collects parse errors.

**`createSampleSpoolModel()`**

Return a sample spool for the sample CSV file.

</details>

### `octoprint_SpoolManagerExtended.common.ErrorMessages`

Turn caught exceptions into messages that are safe to show in the browser.

#### Functions

<details>
<summary>Functions (4)</summary>

**`classifyConnectionError(exception)`**

Maps a database connection exception onto one of a fixed set of sentences.

Used by the diagnostic endpoints (testDatabaseConnection), where a generic "it failed"
would make the feature useless: the point of pressing "Test connection" is to learn
WHY. The user typed the host, port and user name themselves, so they need the failure
class - not those values read back to them together with the driver's internals.

**`userFacingError(action, hint=None)`**

The default: name the operation that failed, point at the log for the detail.

`action` is a short noun phrase describing what was attempted, e.g. "create the
database backup". `hint` adds one sentence the user can act on, when there is one.

**`outdatedSchemeError(action, databaseKind, databaseVersion, pluginVersion, isDatabaseInUse)`**

For an operation that failed on a database whose scheme is older than the plugin's.

`databaseKind` is "internal" or "external". The steps depend on `isDatabaseInUse`: the
'Upgrade database scheme' button, like the automatic upgrade at startup, only works on
the database in use, so a database that is not in use has to be selected and saved
first.

**`classifyFetchError(exception)`**

Reduces a download failure to its class, for the cache status fields.

str(requests.RequestException) carries the whole urllib3 chain: the source URL, the
resolved address, the port and the underlying OS error. The status dicts that hold
this are returned by the SpoolmanDB and TigerTag endpoints, and the settings dialog
only ever displays `status`, `vendor_count` and the counts - so there is nothing to
lose by reporting the class instead, and the full exception is logged either way.

Returns None for None, so a caller can pass an absent error straight through.

</details>

### `octoprint_SpoolManagerExtended.common.EventBusKeys`

Names of the plugin's custom OctoPrint events.

#### class `EventBusKeys`

Names of the plugin's custom events.

### `octoprint_SpoolManagerExtended.common.FilamentDatabaseService`

Download and cache the SpoolmanDB community filament database.

#### class `FilamentDatabaseService`

Download, index and cache the SpoolmanDB community filament database.

<details>
<summary>Methods (5)</summary>

**`build_index(records)`**

Build the vendor/material/product index from the downloaded records.

**Raises**

- `ValueError`: The records are not a list.

**`ensure_index(ttl_days=1, force=False)`**

Return the cached index and its status, refreshing it when it is outdated.

**Parameters**

- `ttl_days`: Days until the cache counts as outdated.
- `force`: Refresh even if the cache is fresh.

**`vendors(ttl_days=1)`**

Return the sorted vendors and the cache status.

**`materials(vendor, ttl_days=1)`**

Return the sorted materials of a vendor and the cache status.

**`products(vendor, material, ttl_days=1)`**

Return the products of a vendor and material and the cache status.

</details>

### `octoprint_SpoolManagerExtended.common.FilamentTagBinary`

Binary helpers for reading tag data (ported from OpenRFID).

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

Not part of upstream's helper set: TigerTag stores the filament quantity in three
bytes, which struct has no format character for.

**`extract_uint32_le(data, pos)`**

Extract a little-endian uint32, or None if out of range.

**`extract_uint32_be(data, pos)`**

Extract a big-endian uint32, or None if out of range.

**`extract_float_le(data, pos)`**

Extract a little-endian float, or None if out of range.

**`extract_double_le(data, pos)`**

Extract a little-endian float64, or None if out of range.

Separate from extract_float_le: Bambu stores the filament diameter as an 8-byte
double, and reading it with the 4-byte helper returns a plausible-looking but
meaningless number rather than failing.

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

Lookup tables for the vendor tag parsers.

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

Keys for vendor tags whose sectors are not protected by the factory key.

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

Return whether a valid key with this name is configured.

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

Tag types, scan results and the generic filament model of the tag parsers
(ported from OpenRFID).

#### class `TagType`

Tag type codes, as reported by the reader (SAK values and NFC-V).

#### class `ScanResult`

Result of a tag scan: tag type, UID and anticollision data.

<details>
<summary>Methods (2)</summary>

_property_ **`uidHex()`**

The UID as upper-case hex string, or None.

**`to_dict()`**

Return the scan result as dict.

</details>

#### class `GenericFilament`

One filament as read off a tag, normalized across all vendor formats.

<details>
<summary>Methods (3)</summary>

_property_ **`rgba()`**

The first color as 0xRRGGBBAA, or 0 without colors.

**`to_dict()`**

Return the filament as dict.

_staticmethod_ **`generate_unique_id(*args)`**

Return a SHA-256 hex id built from the given values.

</details>

#### Functions

<details>
<summary>Functions (3)</summary>

**`tagTypeFromOctoScale(tagTypeString)`**

Return the tag type of an OctoScale tag type name, or UNKNOWN.

**`tagTypeFromSak(sak)`**

Return the tag type of a SAK value, or UNKNOWN.

**`to_rgba(argb)`**

0xAARRGGBB -&gt; 0xRRGGBBAA.

</details>

### `octoprint_SpoolManagerExtended.common.FilamentTagNdef`

Parse NDEF records from raw tag data (ported from OpenRFID).

#### class `NdefRecord`

An NDEF record: TNF, type, MIME type and payload.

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

Vendor filament tag parsers and the dispatch that runs them.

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

Parse raw tag data into a filament, or None if the tag is not this format.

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

Parse raw tag data into a filament, or None if the tag is not this format.

</details>

#### class `SpoolEaseTagParser`

SpoolEase encodes the spool into a tag.spoolease.io URL in an NDEF URI record.

<details>
<summary>Methods (1)</summary>

**`parseTag(scanResult, data)`**

Parse raw tag data into a filament, or None if the tag is not this format.

</details>

#### class `AnycubicTagParser`

Anycubic's own binary page layout - fixed offsets, no NDEF involved.

Ported from src/tag/anycubic/processor.py, itself adapted from
https://github.com/DnG-Crafts/ACE-RFID.

<details>
<summary>Methods (1)</summary>

**`parseTag(scanResult, data)`**

Parse raw tag data into a filament, or None if the tag is not this format.

</details>

#### class `ElegooTagParser`

Elegoo's binary layout, offset by a fixed 0x40 header.

Ported from src/tag/elegoo/processor.py.

<details>
<summary>Methods (1)</summary>

**`parseTag(scanResult, data)`**

Parse raw tag data into a filament, or None if the tag is not this format.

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

Parse raw tag data into a filament, or None if the tag is not this format.

</details>

#### class `KeyedClassicTagParser`

Shared base for Mifare Classic parsers whose sectors are not on the factory key.

Each subclass names the settings entry holding its key. Without a valid entry the
parser disables itself and authenticationKeys() returns None, which the dispatch reads
as "skip me" - the same self-disabling behaviour OpenRFID has, kept deliberately so
the registry needs no filtering and the dispatch no special case.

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
does an aspect that states the colour count ("Bicolor", "Tricolor", "Rainbow") -
TagFormats writes it as the second aspect, because without it a black second colour
reads as none. TD (+44) is stored x10, 1-1000 valid, 0 undefined. Colour 1's alpha
below 255 reads as transparent; a Rainbow aspect over three black colours as
"rainbow".

<details>
<summary>Methods (1)</summary>

**`parseTag(scanResult, data)`**

Parse raw tag data into a filament, or None if the tag is not this format.

</details>

#### class `BambuTagParser`

Bambu Lab's Mifare Classic layout.

Written against the format description in Bambu-Research-Group/RFID-Tag-Guide
(BambuLabRfid.md). That repository carries no licence, so nothing is copied from it -
this is an independent implementation from the documented field offsets, which are
factual interoperability information about someone else's data format.

Needs a salt the user supplies; none ships with this plugin, and without one the
parser disables itself and never claims a tag.

Little-endian throughout (unlike TigerTag). Two details bite otherwise: the diameter
is an 8-byte double, not a float, and the drying time is already in hours.

<details>
<summary>Methods (2)</summary>

**`authenticationKeys(scanResult)`**

Per-sector key A values, or None when no salt is configured.

Key B is not derived: on these tags it is all zeroes and carries nothing, so
asking for it would only cost a re-selection per sector after every key A failure.

**`parseTag(scanResult, data)`**

Parse raw tag data into a filament, or None if the tag is not this format.

Only active when the Bambu key is configured.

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

Parse raw tag data into a filament, or None if the tag is not this format.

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

Parse raw tag data into a filament, or None if the tag is not this format.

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

Parse raw tag data into a filament, or None if the tag is not this format.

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

Parse raw tag data into a filament, or None if the tag is not this format.

</details>

#### Functions

<details>
<summary>Functions (4)</summary>

**`getParser(parserId)`**

Return the parser with the given id, or None.

**`parsersForTagClass(tagClass)`**

Parser descriptors for one protocol class, in the order they should be tried.

Order is significant, not cosmetic: a parser whose recognition is only heuristic
(Qidi, which authenticates with the factory key every blank tag accepts) must run
after the ones that can reject a foreign format outright, or it would claim tags that
are not its own. Descriptors without an explicit parser_order keep their registry
position.

**`instantiateParser(descriptor, keyStore=None)`**

Build a parser from its registry entry.

Parsers that need a user-supplied key take the store in their constructor and disable
themselves when it holds nothing valid; the keyless ones take no arguments at all.
This keeps the "a parser switches itself off" behaviour in the parser rather than
turning the dispatch into a series of special cases.

**`parseTagData(scanResult, data, parserIds=None, keyStore=None)`**

First parser that recognizes the data wins. Returns (filament, diagnostics).

</details>

### `octoprint_SpoolManagerExtended.common.FilamentTagReader`

Read raw tag bytes from an OctoScale and hand them to the parsers.

#### class `TagReadResult`

Outcome of one raw read.

`retryable` mirrors OpenRFID's (data, retryable) contract and is the only field the
dispatch branches on: True means the tag moved or vanished and another attempt may
work, False means this format/key combination is simply wrong. The firmware's `error`
strings are diagnostics only - they are not part of the contract and may be reworded.

<details>
<summary>Methods (2)</summary>

_property_ **`ok()`**

Whether the read returned data.

**`toDiagnostics()`**

Return the read outcome for the diagnostics view.

</details>

#### class `OctoScaleTagReader`

Read the raw bytes of the tag on an OctoScale, retrying where useful.

<details>
<summary>Methods (3)</summary>

**`probe()`**

ScanResult for the tag currently on the reader, or None.

**`readRaw(keyA=None, keyB=None, sectors=None)`**

Start a read job and poll it to completion. Returns a TagReadResult.

**`readRawPerSector(keys, sectors=None)`**

Read a Classic tag whose sectors each need a different key.

The firmware contract takes one key A per request, so a tag like Snapmaker - which
derives a separate key for every sector from the tag UID - has to be read one
sector at a time and reassembled here. The result is a full-size image with unread
sectors left as zeroes, so parsers keep indexing absolute offsets into a 1K dump
and never have to know how the bytes were obtained.

Costly by nature (one HTTP round-trip and one re-selection per sector), so it is
used only when the keys actually differ - see the caller.

</details>

### `octoprint_SpoolManagerExtended.common.FilamentTagToSpool`

Map a filament read from a tag onto the spool fields.

#### Functions

<details>
<summary>Functions (2)</summary>

**`genericFilamentToSpoolFields(filament, uid=None)`**

Flat dict of SpoolManager field names, ready for the edit dialog / wizard.

Only fields the tag actually carries are included - the frontend applies them with
"never clear an existing value" semantics, so an absent key and an empty value have to
stay distinguishable.

**`diagnosticsFor(filament, uid=None, rfidTagKey=None)`**

Everything the tag said that is not a spool field - shown read-only, never
stored.

</details>

### `octoprint_SpoolManagerExtended.common.InventoryReport`

Build the spool inventory report as PDF, CSV or XLSX.

#### Functions

<details>
<summary>Functions (5)</summary>

**`build_database_context_info(databaseSettings, instanceName)`**

Builds a short human-readable string identifying which database the report was
generated from - external DB: host + database name; internal DB: OctoPrint
instance name (Appearance -&gt; Title) + the fixed internal database file name.

instanceName: OctoPrint instance name from Appearance settings (may be None/empty)

**Parameters**

- `databaseSettings`: DatabaseManager.DatabaseSettings (or None) :param


**Returns:** str

**`extract_report_rows(allSpoolModels)`**

Extracts the report header and rows from the given (already filtered/sorted) spool
models. The Notes column is only included when at least one spool actually has notes.


**Parameters**

- `allSpoolModels`: iterable of SpoolModel (may be None/empty)


**Returns:** tuple (headers: list[str], rows: list[list[str]], hasNotes: bool)

**`build_inventory_report_pdf(allSpoolModels, dbContextInfo='')`**

Builds the inventory report as a landscape A4 PDF. Returns a BytesIO positioned
at 0.

**`build_inventory_report_csv(allSpoolModels, dbContextInfo='')`**

Builds the inventory report as CSV (comma-delimited, all fields quoted). Returns
str.

**`build_inventory_report_xlsx(allSpoolModels, dbContextInfo='')`**

Builds the inventory report as an .xlsx workbook. Returns a BytesIO positioned
at 0.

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

Parse the OctoScale firmware version and check it against the minimum.

#### Functions

<details>
<summary>Functions (5)</summary>

**`formatVersion(numbers, suffix=None)`**

Format version numbers and suffix as ``v1.2.3-suffix``.

**`parseVersionBody(body)`**

Parse the body of the device's GET /version.

**Returns:** ``(version, error)``; exactly one of them is None.

**`compareToMinimum(version)`**

Return STATUS_OK, STATUS_TOO_OLD or STATUS_UNKNOWN for a parsed version.

**`evaluateVersionBody(body)`**

Evaluate a /version body into a cacheable result for the frontend.

**Returns:** A dict with ``status``, ``firmwareVersion``, ``requiredVersion``, ``raw`` and ``message``.

**`evaluateUnreachable(errorMessage)`**

Return the result for an OctoScale that could not be reached.

</details>

### `octoprint_SpoolManagerExtended.common.OctoScaleUrl`

Normalize the OctoScale device address.

#### Functions

<details>
<summary>Functions (1)</summary>

**`normalizeOctoScaleUrl(baseUrl)`**

Return the OctoScale address as base URL without trailing slash, or None.

</details>

### `octoprint_SpoolManagerExtended.common.OctoScaleWeight`

Parse the weight reported by the OctoScale.

#### Functions

<details>
<summary>Functions (1)</summary>

**`parseWeightBody(body)`**

Parse the body of the device's GET /weight.

**Returns:** ``(weight, error)``; exactly one of them is None.

</details>

### `octoprint_SpoolManagerExtended.common.OpenPrintTag`

Encode spools as OpenPrintTag NFC payloads (CBOR in an NDEF message).

#### class `UnresolvedFieldKeyError`

Bases: `Exception`

A field has no key in the OpenPrintTag field map.

#### class `Float32`

Marks a value to be encoded as 32-bit CBOR float.

#### Functions

<details>
<summary>Functions (17)</summary>

**`encodeCBOR(value)`**

Encode a value as CBOR bytes.

**`decodeCBOR(data, offset=0)`**

(value, nextOffset) for one CBOR item starting at offset. Mirror of encodeCBOR's
subset only - just enough to read back what this module (and OctoScale's firmware,
which uses the same subset) can write. Raises ValueError on anything else, which the
caller treats like any other "not a valid tag" outcome.

**`buildNDEFMessage(payload, mimeType=OPENPRINTTAG_MIME_TYPE)`**

Wrap a payload into a single-record NDEF message with the given MIME type.

**`isOverUtf8ByteLimit(value, maxBytes)`**

Return whether a text is longer than ``maxBytes`` in UTF-8.

**`materialTypeIndex(material)`**

Return the OpenPrintTag material type index of a material, or None.

**`spoolModelToFields(spoolModel)`**

Map a spool onto the OpenPrintTag main and aux section fields.

**`fieldsForJson(fields)`**

The field map rendered so it can be serialized as JSON.

Two kinds of value in this map cannot go into JSON as they are: Float32 markers, and
the raw byte strings the spec uses for colours. Only the preview endpoint needs this -
the encoder itself must keep receiving the original values, or the payload silently
changes.

**`getUnresolvedFieldNames(fields)`**

Return the fields that have no key in the field map.

**`getDroppedFieldNames(spoolModel)`**

Return the spool fields that OpenPrintTag cannot hold.

**`getTruncatedFieldNames(spoolModel)`**

Return the spool fields that are cut to fit the tag.

**`isEncodingComplete(fields)`**

Return whether every field has a key in the field map.

**`encodeSection(sectionName, sectionFields)`**

Encode the fields of one section as CBOR map.

**Raises**

- `UnresolvedFieldKeyError`: A field has no key.

**`encodeFields(fields)`**

Encode the main and aux sections into the tag payload.

**`buildTagPayload(spoolModel)`**

Return the complete OpenPrintTag NDEF message for a spool.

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

Decide whether a spool found by RFID key is the tag's spool or only shares the key.

#### Functions

<details>
<summary>Functions (5)</summary>

**`isAmbiguous(matchingSpoolCount)`**

True when more than one spool carries the key that was just looked up.

DatabaseManager.loadSpoolByRfidTagKey() resolves this silently by newest-first
ordering, so without this the caller cannot tell a single unambiguous hit from an
arbitrary pick between several equally valid ones.

**`isForeignTagFormat(tagFormat)`**

True when a parser identified the tag as a format that carries no SpoolManager id.

The read path parses the tag itself and therefore knows the format by name - a
stronger answer than the firmware's idSource, and available on the Mifare path too.
Anything unrecognized answers False: an unknown format is an open question, not a
foreign tag.

**`isForeignTagPayload(idSource)`**

True when the tag on the reader carries a verified payload that is not ours.

The OctoScale firmware reports "extendedNoId" for a tag whose format it recognized and
verified but which holds no SpoolManager id - TigerTag and OpenPrintTag. Such a tag
cannot legitimately belong to any spool in this database, so a spool found for it was
found by its UID key alone and is a collision, not an identification. This is the
signal that catches the reported case, where a foreign tag resolved to an unrelated
spool.

Every other value answers False, including the empty string an unfinished read or an
older firmware sends - an unanswered question must not read as "checked, and it is
foreign".

**`isOwnWrite(matchedSpoolKeySource)`**

True when the matched spool's key was taught in by this plugin writing the tag - a
TigerTag or OpenPrintTag the plugin wrote for that very spool. Its format is foreign,
the match is not a coincidence.

**`describeMatch(matchingSpoolCount, idSource=None, tagFormat=None, matchedSpoolKeySource=None)`**

The caveat for one lookup result, as {"foreignTag": bool, "ambiguous": bool}.

Callers supply whichever evidence they have: the read path knows the parsed format,
the write path has only the firmware's idSource, and a lookup from a typed string has
neither. Either source alone is enough to call a tag foreign - they answer the same
question from two directions and never contradict each other for a tag that is
genuinely ours.

matchedSpoolKeySource is SpoolModel.rfidTagKeySource of the spool that was found: a
key the plugin taught in after writing the tag itself (isOwnWrite) makes a
foreign-format tag a legitimate match - the plugin writes TigerTag and OpenPrintTag
too. Ambiguity is untouched by it: a second spool sharing the key is still a second
spool.

Both flags default to False, which is also what a caller on an older code path
produces - so a missing answer never reads as "this match is fine".

</details>

### `octoprint_SpoolManagerExtended.common.RfidTeachIn`

Decide whether to teach a spool its RFID tag key after an OpenPrintTag write.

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
conflictingSpoolId: databaseId of whatever spool loadSpoolByRfidTagKey(newKey)
    currently resolves to, or None if nothing does.
targetSpoolId: databaseId of the spool the tag was just written for.
force: True to override an existing-key-differs or collision block.

Returns (shouldSave, reason). shouldSave is True only when the caller should write
newKey onto the target spool; reason is always one of the REASON_* constants above and
explains the outcome either way (including the non-error "unchanged"/"taught" cases).

An existing key that is only the legacy suffix form of newKey (isLegacySuffixKeyOf())
does not block: it is replaced without force, and reported as "taught".

</details>

### `octoprint_SpoolManagerExtended.common.SettingsKeys`

Keys of the plugin settings and their fixed values.

#### class `SettingsKeys`

Constants for the plugin's settings keys and values.

### `octoprint_SpoolManagerExtended.common.StringUtils`

String, number, date and duration conversion helpers.

#### Functions

<details>
<summary>Functions (15)</summary>

**`multiple_replace(text, adict)`**

Replace every key of ``adict`` found in ``text`` with its value in one pass.

**`secondsToText(secs)`**

Return a number of seconds as compact days, hours, minutes and seconds.

**`formatTimeDelta(tdelta, fmt='{D:02}d {H:02}h {M:02}m {S:02}s', inputtype='timedelta')`**

Format a timedelta with the ``{D}``, ``{H}``, ``{M}`` and ``{S}`` fields of
``fmt``.

Returns an empty string if ``tdelta`` is not a timedelta.

**`compactTimeDeltaFormatter(tdelta, inputtype='timedelta')`**

Format a timedelta compactly, leaving out leading zero units.

Returns an empty string if ``tdelta`` is not a timedelta.

**`formatSave(pattern, value, defaultString)`**

Format a value with ``pattern``; ``defaultString`` for None.

**`formatDateTime(dateTimeValue)`**

Format a datetime as ``dd.mm.yyyy HH:MM`` or a date as ``dd.mm.yyyy``.

**`formatFloat(floatValue)`**

Format a number with one decimal; empty for None or invalid values.

**`formatInt(intValue)`**

Format a number without decimals; empty for None or invalid values.

**`transformToDateTimeOrNone(dateTimeString)`**

Parse ``dd.mm.yyyy`` or ``dd.mm.yyyy HH:MM`` into a datetime, or None if empty.

**`transformFromIsoToDateTimeOrNone(dateTimeString)`**

Parse an ISO date or date-time into a datetime, or None if empty.

**`isEmpty(value)`**

Return whether a value is None or only whitespace.

**`isNotEmpty(value)`**

Return whether a value has non-whitespace content.

**`to_bytes(s_or_u, encoding='utf-8', errors='strict')`**

Make sure ``s_or_u`` is a bytestring.

**`to_unicode(s_or_u, encoding='utf-8', errors='strict')`**

Make sure ``s_or_u`` is a unicode string.

**`to_native_str(s_or_u)`**

Make sure ``s_or_u`` is a 'str'.

</details>

### `octoprint_SpoolManagerExtended.common.TagFormats`

Choose and build the payload written onto an NFC tag.

#### Functions

<details>
<summary>Functions (4)</summary>

**`resolveTemperatureRange(spoolModel)`**

Return the spool's min/max temperature; a missing end falls back to the target.

**`getTagFormat(formatId)`**

Return the tag format with the given id, or None.

**`isSupported(formatId)`**

Return whether a tag format can be written by the firmware.

**`formatForTagType(tagType, nfcvFormatSetting=None, ntagFormatSetting=None)`**

Return the tag format to write for a tag type and the format settings.

Unsupported preferences fall back to the default, so the result is always
something the firmware can write.

</details>

### `octoprint_SpoolManagerExtended.common.TigerTagIdService`

Download and cache TigerTag's id-to-label tables.

#### class `TigerTagIdService`

Download and cache TigerTag's id tables, falling back to the shipped snapshot.

<details>
<summary>Methods (3)</summary>

**`ensure_index(ttl_days=7, force=False)`**

Returns (data-dict-by-section, status-dict). data is never empty on IOError -
it falls back to the shipped snapshot so tag reading/writing degrades to the same
"Unknown(&lt;id&gt;)"/unresolved behaviour as before this service existed, rather than
losing lookups entirely because of a network hiccup.

**`label(section, identifier, ttl_days=7)`**

Return the label of a TigerTag id, or None.

**`id_for_label(section, label, ttl_days=7)`**

Reverse lookup: label -&gt; id, case-insensitive exact match. None when no entry
matches - callers must treat that as "field omitted", not an error.

</details>

### `octoprint_SpoolManagerExtended.common.UnverifiableSpoolId`

Decide whether a spool id read from a tag can be trusted.

#### Functions

<details>
<summary>Functions (1)</summary>

**`isSpoolIdUnverifiable(spoolId, occupancy, hasExtendedData, spoolExistsInDatabase)`**

Decides whether the spool id read off a tag should be treated as unverifiable.

spoolId: the id the firmware parsed off the tag, or None when it reported none.
occupancy: the firmware's occupancy verdict ("empty" | "foreign" | "", older firmware
    omits it and the caller passes "").
hasExtendedData: True when the tag carries a self-describing OctoScale payload - that
    payload is magic- and CRC-checked, so an id read from it is trustworthy regardless
    of occupancy.
spoolExistsInDatabase: True when spoolId resolves to a spool here.

Returns True only when all of: an id was reported, the firmware saw data it could not
identify, the tag carries no verified extended payload, and the id matches no spool in
this database. Any of those failing means the normal (unchanged) handling applies.

</details>

### `octoprint_SpoolManagerExtended.common`

Shared helpers: tags, CSV, reports, formatting and settings keys.

### `octoprint_SpoolManagerExtended.models.BaseModel`

Base class of the plugin's database models.

#### class `BaseModel`

Bases: `Model`

Base model with an auto id and a creation time; tables get the ``spo_`` prefix.

#### Functions

<details>
<summary>Functions (1)</summary>

**`make_table_name(model_class)`**

Return the table name of a model: ``spo_`` plus the lower-case class name.

</details>

### `octoprint_SpoolManagerExtended.models.PluginMetaDataModel`

Database model of the plugin's metadata, such as the schema version.

#### class `PluginMetaDataModel`

Bases: `BaseModel`

A key/value pair of plugin metadata, such as plugin and schema version.

### `octoprint_SpoolManagerExtended.models.SpoolModel`

Database model of a spool.

#### class `RoundedIntegerField`

Bases: `IntegerField`

Whole number that rounds a fraction, where IntegerField would cut it off.

<details>
<summary>Methods (1)</summary>

**`adapt(value)`**

Round a float, leave everything else to IntegerField.

</details>

#### class `SpoolModel`

Bases: `BaseModel`

A filament spool: material, vendor, color, weights, costs, temperatures and tag
data.

### `octoprint_SpoolManagerExtended.models`

Peewee database models of the plugin.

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

Availability topic of this instance (``&lt;topic&gt;/status``).

_property_ **`deviceId()`**

Home Assistant device id built from node and slug.

_property_ **`birthTopic()`**

Home Assistant birth/status topic (``&lt;prefix&gt;/status``).

_property_ **`configWildcard()`**

Subscription pattern matching all discovery configs of this device.

**`configTopic(component, objectId)`**

Return the discovery config topic for a component and object id.

**`isConfigTopic(topic)`**

Return whether ``topic`` is a discovery config topic of this device.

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

Whether publishing is currently enabled.

_property_ **`available()`**

Whether the OctoPrint-MQTT publish helper is available.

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

Measure the extruded filament per tool from the G-code sent to the printer.

#### class `NewFilamentOdometer`

Count the extruded filament per tool from G-code lines.

<details>
<summary>Methods (8)</summary>

**`set_g90_extruder(flag=False)`**

Set whether G90/G91 also switch the extruder between absolute and relative.

**`reset()`**

Reset position and extrusion of all tools.

**`start_file()`**

Take on what a file may expect at its start: tool 0, absolute, E at zero.

**`start_count()`**

Count from zero again; modes, active tool and position stay.

**`reset_extruded_length()`**

Reset the extruded length of all tools.

**`processGCodeLine(line)`**

Update the extrusion from one G-code line.

**`getCurrentTool()`**

Return the index of the active tool.

**`getExtrusionAmount()`**

Return the extruded length per tool.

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
<summary>Members (7)</summary>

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

**`_patchNoteEditorLinkFormat(noteEditor)`**

Make the note editor normalize link URLs before Quill's own sanitizer runs.

**Parameters**

- `noteEditor` (Object): Quill editor.

**`linkFormat.sanitize(url)`**

Normalize a link URL, then run the original sanitizer on it.

**Parameters**

- `url` (string): Entered URL.

**Returns (string):** Sanitized URL.

**`_addGetHtmlHelper(noteEditor)`**

Add a \`getHtml()\` method to the note editor.

**Parameters**

- `noteEditor` (Object): Quill editor.

**`noteEditor.getHtml()`**

Return the editor content as HTML.

**Returns (string):** HTML.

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
<summary>Members (3)</summary>

**`resetPluginSettings(pluginSettingsStorage, newSettings)`**

Write new values into the plugin settings observables, one level of nesting deep.

**Parameters**

- `pluginSettingsStorage` (Object): Settings observables.
- `newSettings` (Object): New values.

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
<summary>Members (59)</summary>

**`_buildRequestQuery(data)`**

Build a URL query string from a data object; a string is returned as-is.

**Parameters**

- `data` (Object|string): Query values.

**Returns (string):** Query string.

**`_addApiKeyIfNecessary(urlContext)`**

Append the UI API key to a URL, if there is one.

**Parameters**

- `urlContext` (string): URL.

**Returns (string):** URL with the API key.

**`_buildPluginUrl(path)`**

Return the URL of a plugin route.

**Parameters**

- `path` (string): Route path.

**Returns (string):** URL.

**`_buildFetchOptions(options)`**

Build fetch() options with OctoPrint's request headers.

**Parameters**

- `options` (Object): Method, body and headers.

**Returns (Object):** Fetch options.

**`_callApi(url, options, onDone, onFail)`**

Call a plugin route with fetch() and hand the JSON result to the callbacks.

**Parameters**

- `url` (string): URL.
- `options` (Object): Request options.
- `onDone` (Function): Called with the response data.
- `onFail` (Function): Called on failure.

**`_callSpoolmanDb(path, callback)`**

Call a SpoolmanDB route once for all callers waiting on the same path.

**Parameters**

- `path` (string): Route path with query.
- `callback` (Function): Called with the response.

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
<summary>Members (47)</summary>

**`addColor()`**

Adds a color slot for a multi-color spool.

**`removeColor()`**

Removes the last color slot.

**`_spoolmanEnabled()`**

Check whether the SpoolmanDB catalog is enabled.

**Returns (boolean):** True if enabled.

**`_mergeCatalogValues(existing, additional)`**

Merge catalog values without duplicates, ignoring case.

**Parameters**

- `existing` (Array&lt;string&gt;): Values already known.
- `additional` (Array&lt;string&gt;): Values to add.

**Returns (Array&lt;string&gt;):** Merged values.

**`_updateVendorGroups(spoolmanVendors)`**

Group the vendor choices into local vendors and SpoolmanDB vendors.

**Parameters**

- `spoolmanVendors` (Array&lt;string&gt;): Vendors from SpoolmanDB.

**`selectVendor(vendor)`**

Takes a vendor from the catalog suggestions.

**Parameters**

- `vendor` (string): Vendor name.

**`_loadSpoolmanVendors()`**

Load the SpoolmanDB vendors, if the catalog is enabled.

**`_loadSpoolmanProducts()`**

Load the SpoolmanDB products of the chosen vendor and material.

**`_loadSpoolmanMaterials(vendor)`**

Load the SpoolmanDB materials of a vendor.

**Parameters**

- `vendor` (string): Vendor.

**`_applySpoolmanTemperatures(product)`**

Take the temperatures of a SpoolmanDB product, unless a tag drives the flow.

**Parameters**

- `product` (Object): SpoolmanDB product.

**`_applySpoolmanColor(product)`**

Take the color of a SpoolmanDB product, unless the color was edited.

**Parameters**

- `product` (Object): SpoolmanDB product.

**`_applySpoolmanFinish(product)`**

Take the finish of a SpoolmanDB product.

**Parameters**

- `product` (Object): SpoolmanDB product.

**`_validSpoolmanDocumentUrl(value)`**

Return a document URL of SpoolmanDB if it is a valid http(s) URL.

**Parameters**

- `value` (string): URL.

**Returns (?string):** URL, or null.

**`_applySpoolmanDocuments(product)`**

Add the document links of a SpoolmanDB product to the notes, unless edited.

**Parameters**

- `product` (Object): SpoolmanDB product.

**`_suggestDensityForMaterial(materialName)`**

Suggest the density of a known material.

**Parameters**

- `materialName` (string): Material.

**`selectedWeightUnit()`**

Display unit for every weight shown in the wizard. pluginSettings is only assigned in
initBinding, so this has to tolerate null - hence the read through the helper rather than
a captured reference.

**`skipWeighing()`**

Leaves the weight step without a scale reading.

**`_isTemperatureRangePairValid()`**

Check that every min/max temperature pair is empty or ordered.

**Returns (boolean):** True if valid.

**`isPairValid(minValue, maxValue)`**

Check that min is not above max; empty values are valid.

**Parameters**

- `minValue` (any): Minimum.
- `maxValue` (any): Maximum.

**Returns (boolean):** True if valid.

**`goNext()`**

Validates the current step and moves to the next one.

**`goBack()`**

Moves to the previous step.

**`_leaveCurrentStep()`**

Stop what the current wizard step runs, such as weighing.

**`_enterCurrentStep()`**

Start what the current wizard step needs, such as the tag reader.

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

**`_findMatchingTemplateSpool(vendor, material)`**

Return the template spool of a vendor and material.

**Parameters**

- `vendor` (?string): Vendor.
- `material` (?string): Material.

**Returns (?Object):** Template spool, or null.

**`_applyU1RfidPrefill()`**

Prefill the wizard from a tag read by the Snapmaker U1.

**`applyReadTagValues()`**

Copies the values read off a vendor tag into the wizard, then moves on. Only ever on
an explicit click - the read result is a suggestion.

**`_composeColor()`**

Compose the spool color code from the chosen colors.

**`_applyColorValue(colorValue)`**

Take a color code into the wizard.

**Parameters**

- `colorValue` (string): Color code.

**`_createColorPickers()`**

Create the color pickers of the wizard.

**`_applySuggestedColorName(colorValue)`**

Set the color name suggested for a color, if there is one.

**Parameters**

- `colorValue` (string): Color code.

**`totalCombinedWeightChanged()`**

The backend stores totalWeight (filament only) and spoolWeight (empty core) separately,
while the wizard asks for the combined weight that a scale actually shows. Keep the
filament share in sync so the created spool has sensible values in every field.

**`_syncFilamentWeight()`**

Derive the filament weight from the combined weight and the spool weight.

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
<summary>Members (3)</summary>

**`init(element, valueAccessor, allBindings)`**

Binds a number input: marks typed or pasted garbage as invalid instead of letting it
vanish, and registers the field so Save stays blocked while it is invalid.

**`setInvalidFlag(isInvalid)`**

Mark the input as invalid and track it in the invalid fields.

**Parameters**

- `isInvalid` (boolean): Whether the input is invalid.

**`updateValidity()`**

Update the invalid flag from the input's validity and rejected pastes.

</details>

#### `SpoolManagerExtendedEditSpoolDialog()`

Edit dialog of one spool, also used to add a spool the classic way.

<details>
<summary>Members (114)</summary>

**`_refreshNextSpoolId()`**

Load the id a new spool will get.

**`_substituteDisplayNameVariables(displayName)`**

Replace the \`{...}\` variables of a display name with spool values.

**Parameters**

- `displayName` (string): Name with variables.

**Returns (string):** Name with values.

**`asText(value)`**

Return a value as text; empty for null or undefined.

**Parameters**

- `value` (any): Value.

**Returns (string):** Text.

**`_spoolmanEnabled()`**

Check whether the SpoolmanDB catalog is enabled.

**Returns (boolean):** True if enabled.

**`_updateVendorGroups(spoolmanVendors)`**

Group the vendor choices into local vendors and SpoolmanDB vendors.

**Parameters**

- `spoolmanVendors` (Array&lt;string&gt;): Vendors from SpoolmanDB.

**`selectVendor(vendor)`**

Takes a vendor from the catalog suggestions.

**Parameters**

- `vendor` (string): Vendor name.

**`_loadSpoolmanVendors()`**

Load the SpoolmanDB vendors, if the catalog is enabled.

**`_loadSpoolmanProducts()`**

Load the SpoolmanDB products of the spool's vendor and material.

**`_loadSpoolmanMaterials()`**

Load the SpoolmanDB materials of the spool's vendor.

**`_applySpoolmanTemperatures(product)`**

Take the temperatures of a SpoolmanDB product, unless the U1 drives the flow.

**Parameters**

- `product` (Object): SpoolmanDB product.

**`_applySpoolmanColor(product)`**

Take the color of a SpoolmanDB product, unless the color was edited.

**Parameters**

- `product` (Object): SpoolmanDB product.

**`_applySpoolmanFinish(product)`**

Take the finish of a SpoolmanDB product.

**Parameters**

- `product` (Object): SpoolmanDB product.

**`_applyDefaultViewMode()`**

Use the configured default view mode unless the user chose one in this browser.

**`toggleSimpleMode()`**

Switches between the simple and the full view.

**`_hasValue(rawValue)`**

Check whether a field value counts as filled.

**Parameters**

- `rawValue` (any): Value.

**Returns (boolean):** True if filled.

**`_collectHiddenFieldsWithData()`**

Return the fields hidden in simple mode that hold data.

**Returns (Array&lt;string&gt;):** Field labels.

**`_warnIfTemplateHasSimpleHiddenData()`**

Warn when a template has data in fields that simple mode hides.

**`switchToFullViewFromWarning()`**

Warning-dialog actions

**`stayInSimpleViewFromWarning()`**

Closes the hidden fields warning and stays in the simple view.

**`_snapshotSpoolInUse()`**

Remember whether the edited spool is selected for a tool.

**`toggleOctoScaleWeighing()`**

Starts or stops the live OctoScale reading.

**`_measuredGrams()`**

Return the weight measured by the OctoScale.

**Returns (?number):** Grams, or null.

**`_numberOrNull(observable)`**

Return an observable's value as number.

**Parameters**

- `observable` (Function): Observable.

**Returns (?number):** Number, or null.

**`_clearWeightEstimatedLabel()`**

Remove the "weight estimated" label from the spool.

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

**`_applyAllReadTagValues()`**

Take all values read from the tag into the spool.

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

**`_isTemperatureRangePairValid(minValue, maxValue)`**

Check that min is not above max; empty values are valid.

**Parameters**

- `minValue` (any): Minimum.
- `maxValue` (any): Maximum.

**Returns (boolean):** True if valid.

**`_isEveryMandatoryFieldValid()`**

Check that every mandatory field is filled.

**Returns (boolean):** True if valid.

**`_isEveryFilledDateFieldValid()`**

Check that every filled date field has a valid date.

**Returns (boolean):** True if valid.

**`isEmptyOrValid(value, format)`**

Check that a date is empty or matches the format.

**Parameters**

- `value` (string): Date text.
- `format` (string): Moment format.

**Returns (boolean):** True if valid.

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

**`_ensureTranslucentPattern(tintColor, patternIndex)`**

Create the SVG pattern that shows a translucent filament color.

**Parameters**

- `tintColor` (string): Color.
- `patternIndex` (number): Pattern number.

**Returns (string):** Pattern id.

**`_clearTranslucentPatterns()`**

Remove the translucent filament patterns from the SVG.

**`_reColorFilamentIcon(newColor)`**

Color the filament icon with the spool colors.

**Parameters**

- `newColor` (string): Color code.

**`initBinding(apiClient, pluginSettings, printerProfilesViewModel, printerStateViewModel)`**

Keeps the API client, the plugin settings and the printer view models, and sets up
the weight calculation.

**Parameters**

- `apiClient` (Object): SpoolManagerExtendedAPIClient.
- `pluginSettings` (Object): The plugin's settings observables.
- `printerProfilesViewModel` (Object): OctoPrint's printer profiles view model.
- `printerStateViewModel` (Object): OctoPrint's printer state view model.

**`closeOverwriteConfirmDialog()`**

Close the overwrite confirmation dialog, if open.

**`writeTagWithConfirmation()`**

Resolves the pending overwrite question (if any) before writing, then writes.
Returns without writing if a modal had to be shown - writeTag() is called from
its onproceed instead, once the user actually confirms.

**`selectedLengthUnit()`**

Return the configured length unit.

**Returns (string):** Unit.

**`selectedWeightUnit()`**

Return the configured weight unit.

**Returns (string):** Unit.

**`_makeUnitDisplayKo(baseKo, unitFunction, unitFactors)`**

Create a computed that shows and edits a value in the selected unit.

**Parameters**

- `baseKo` (Function): Observable in the base unit.
- `unitFunction` (Function): Returns the selected unit.
- `unitFactors` (Object): Factors by unit.

**Returns (Function):** Writable computed.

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

**`getValueOrZero(x)`**

Return an observable's value as number, or 0.

**Parameters**

- `x` (Function): Observable.

**Returns (number):** Number.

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

**`_createSpoolItemForEditing()`**

Create the editable spool item of the dialog.

**`createSpoolItemForTable(spoolData)`**

Read-only SpoolItem for the table.

**Parameters**

- `spoolData` (Object): Spool as sent by the server.

**Returns (Object):** SpoolItem.

**`_updateActiveSpoolItem(spoolData)`**

Load spool data into the edited spool item.

**Parameters**

- `spoolData` (Object): Spool data.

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

**`_copySpoolItemForEditing(spoolItem)`**

Start a new spool as copy of another.

**Parameters**

- `spoolItem` (Object): Spool to copy.

**`_dirtyFieldLabel(key)`**

Return the label of a changed field.

**Parameters**

- `key` (string): Field key.

**Returns (string):** Label.

**`_dirtyValueToText(value)`**

Return a changed value as text.

**Parameters**

- `value` (any): Value.

**Returns (string):** Text.

**`_captureFormState()`**

Capture the current form values, to detect unsaved changes.

**Returns (Object):** Values by field.

**`_getUnsavedChanges()`**

Return the fields changed since the form was loaded.

**Returns (Array&lt;Object&gt;):** Changes.

**`refreshUnsavedChangesFlag()`**

Updates whether the form differs from what was loaded.

**`_resetFormSnapshot()`**

Take the current form values as unchanged state.

**`_buildUnsavedChangesMessage(changes)`**

Build the message listing unsaved changes (at most 12).

**Parameters**

- `changes` (Array&lt;Object&gt;): Changes.

**Returns (string):** Message.

**`_closeSpoolDialog()`**

Close the spool dialog without asking.

**`_confirmDiscardUnsavedChanges()`**

Ask before discarding unsaved changes.

**Returns (boolean):** True if the dialog may close now.

**`_collectServerDifferences(currentSpool)`**

Return the fields where the server's spool differs from the form.

**Parameters**

- `currentSpool` (Object): Spool as on the server.

**Returns (Array&lt;Object&gt;):** Differences.

**`_describeConflictChanges(currentSpool)`**

Describe the server's changes for the conflict dialog.

**Parameters**

- `currentSpool` (Object): Spool as on the server.

**Returns (Array&lt;string&gt;):** Descriptions.

**`_applyServerSpool(serverSpool)`**

Load the server's version of the spool into the form.

**Parameters**

- `serverSpool` (Object): Spool as on the server.

**`_refreshSpoolIfChangedElsewhere(onDone)`**

Reload the spool if it was changed elsewhere, then continue.

**Parameters**

- `[onDone]` (Function): Called afterwards.

**`readTagWithCurrentSpool()`**

"Read tag" on the dialog: the tag is compared against the form, so the form has to
show the database's current state first. Sequential on purpose - the import dialog
that follows a successful read freezes its comparison rows when it opens.

**`_handleSaveConflict(conflict)`**

Handle a save conflict: the spool was deleted or changed elsewhere.

**Parameters**

- `conflict` (Object): Conflict data.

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
<summary>Members (6)</summary>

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

**`octoscaleFirmwareTooOldReason()`**

Return the message for an OctoScale firmware that is too old.

**Returns (string):** Message.

**`octoscaleFirmwareUnverifiedReason()`**

Return the message for an OctoScale firmware that could not be checked.

**Returns (string):** Message.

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

Knockout view model of a single spool, shared by the table, the sidebar and
the dialogs.

<details>
<summary>Members (9)</summary>

const **`MATERIALS_DENSITY_MAP`**

Note: depends on sources concatenation order as defined in __init__.py & performed by Octoprint.
If it ever fails because of architectural change in Octoprint,
consider moving these "imports" to a closure ensured to run after everything loads.

**`_getValueOrZero(x)`**

Return a value as number, or 0.

**Parameters**

- `x` (any): Value.

**Returns (number):** Number.

**`SpoolItem(spoolData, params)`**

One spool with an observable per field, shared by table, sidebar, edit dialog and wizard.

**Parameters**

- `spoolData` (Object): Spool as sent by the server.
- `params` (Object): `catalogs` for the vendor, material and color lists.

**`createDatePartKO(dateTimeKO)`**

Create a computed for the date part of a date-time observable.

**Parameters**

- `dateTimeKO` (Function): Date-time observable.

**Returns (Function):** Writable computed.

**`createTimePartKO(dateTimeKO)`**

Create a computed for the time part of a date-time observable.

**Parameters**

- `dateTimeKO` (Function): Date-time observable.

**Returns (Function):** Writable computed.

**`composeColor()`**

Compose the spool color code from base and additional colors.

**`onBaseColorPicked(newValue)`**

Take a newly picked base color.

**Parameters**

- `newValue` (string): Color code.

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
<summary>Members (11)</summary>

**`registerSpoolSelectionTableComp()`**

Registers the knockout component `spmx-select-spool-table`.

**`_viewModelFunction(params)`**

View model of the spool selection table component.

**Parameters**

- `params` (Object): Component parameters.

**`clearFilterSelectionQuery()`**

Clears the text filter.

**`_loadFilterSelectionsFromBrowserStorage()`**

Load the filter selections stored in the browser.

**Returns (boolean):** False without local storage.

**`_storeFilterSelectionsToBrowserStorage()`**

Store the filter selections in the browser.

**Returns (boolean):** False without local storage.

**`_stringToArray(stringValues)`**

Split a stored "^"-separated string into values.

**Parameters**

- `stringValues` (string): Stored text.

**Returns (Array&lt;string&gt;):** Values.

**`_arrayToString(arrayValues)`**

Join values into a "^"-separated string for storage.

**Parameters**

- `arrayValues` (Array&lt;string&gt;): Values.

**Returns (string):** Stored text.

**`dateSortCallback(fieldAccessor, sortOrientation)`**

Return a comparator that sorts by a date field.

**Parameters**

- `fieldAccessor` (Function): Returns the date of an item.
- `sortOrientation` (string): Sort direction.

**Returns (Function):** Comparator.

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

**`_executeFilter()`**

Apply the filter selection to the spool list.

</details>

### `octoprint_SpoolManagerExtended/static/js/SpoolManager-mqtt.js`

Shared MQTT settings tab: topic preview, status line and the field adapter.
Keep this file identical in SpoolManagerExtended, TempETA and
MaintenanceManagerProPlus; only NAMESPACE differs. Pure functions run under
Node for the tests.

Author: Ajimaru
License: AGPLv3

<details>
<summary>Members (11)</summary>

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

**`setting(key)`**

Return the value of an MQTT setting by its logical key.

**Parameters**

- `key` (string): Logical key, mapped to a setting name by \`options.keys\`.

**Returns (any):** The setting observable, or null if it is missing.

**`refresh()`**

Load the MQTT status and the instance-name placeholder from the plugin.

**`done()`**

Clear the refreshing flag once the status request has finished.

</details>

### `octoprint_SpoolManagerExtended/static/js/SpoolManager.js`

View model of SpoolManagerExtended: spool table, sidebar, selection, settings page,
print start check, OctoScale and RFID settings, database and migration actions, and the
messages from the server.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

<details>
<summary>Members (1)</summary>

**`window.spmSpoolColorCss(color)`**

Return the CSS background of a spool color, multi-color as gradient.

**Parameters**

- `color` (any): Color code or observable.

**Returns (string):** CSS value.

</details>

#### `SpoolManagerExtendedViewModel(parameters)`

Spool table, sidebar, dialogs and the plugin's settings page.

**Parameters**

- `parameters` (Array): loginStateViewModel, settingsViewModel, printerStateViewModel, filesViewModel and printerProfilesViewModel.

<details>
<summary>Members (106)</summary>

**`loadSettingsFromBrowserStore()`**

Load the table settings stored in the browser.

**Returns (boolean):** False without local storage.

**`formatAnalysisFileSize(bytes)`**

Format a file size for the upload analysis list.

**Parameters**

- `bytes` (number): Size.

**Returns (string):** Size text.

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

**`getUrlParameter(sParam)`**

Return a parameter of the page URL.

**Parameters**

- `sParam` (string): Parameter name.

**Returns (string|boolean|undefined):** Value; true without value.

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

**`applyFirmwareVerdict(responseData)`**

Take the OctoScale firmware check result.

**Parameters**

- `responseData` (Object): Server response.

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

**`_runDatabaseSchemeUpgrade(isExternal)`**

Upgrade the database schema after downloading a backup.

**Parameters**

- `isExternal` (boolean): Whether the external database is upgraded.

**`handleUpgradeResponse(responseData)`**

Show the result of the schema upgrade.

**Parameters**

- `responseData` (Object): Server response.

**`handleDownloadError(error)`**

Stop the upgrade because the backup download failed.

**Parameters**

- `error` (any): Error.

**`pad(value)`**

Pad a number below ten with a leading zero.

**Parameters**

- `value` (number): Number to pad.

**Returns (string):** Two-digit number.

**`formatFileSize(bytes)`**

Format a file size in B, KB or MB.

**Parameters**

- `bytes` (number): Size.

**Returns (string):** Size text.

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

**`_runLegacyMigration(overwriteExisting, fileNames)`**

Migrate the data of the previous SpoolManager install.

**Parameters**

- `overwriteExisting` (boolean): Replace existing spools.
- `fileNames` (Array&lt;string&gt;): Files to migrate.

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

**`_undoLegacyMigration(undoKind, title, message)`**

Ask, then undo the legacy migration.

**Parameters**

- `undoKind` (string): "database" or "settings".
- `title` (string): Dialog title.
- `message` (string): Dialog message.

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

**`_runDBRestoreFromUpload()`**

Restore the local database from the uploaded file, after a backup.

**`runDbRestore()`**

Send the uploaded database file to the server.

**`performSQLImportFromUpload()`**

Imports the chosen SQL dump after a safety backup.

**`_runSQLImportFromUpload()`**

Import the uploaded SQL dump into the external database, after a backup.

**`runSqlImport()`**

Send the uploaded SQL dump to the server.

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

**`_runCSVImportFromUpload()`**

Import the uploaded CSV file, after a backup.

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

**`formatSpoolsWithWeightInSidebar(filament)`**

Format the required filament of a tool for the sidebar.

**Parameters**

- `filament` (Object): Filament of a tool.

**Returns (string):** Text.

**`replaceFilamentView()`**

Replace OctoPrint's filament list in the state panel by the plugin's view.

**`koText(text)`**

Escape a text for a Knockout string literal inside an HTML
attribute.

**Parameters**

- `text` (string): Text.

**Returns (string):** Escaped text.

**`deselectSpoolForSidebar(toolIndex)`**

Removes the spool from a tool.

**Parameters**

- `toolIndex` (number): Tool.

**`_isLazySelectorEnabled()`**

Check whether the lazy spool selector is enabled.

**Returns (boolean):** True if enabled.

**`updateAvailableSpoolSlots()`**

Resizes the sidebar spool slots to match the printer profile's extruder count.

**Returns (boolean):** True if empty slots were added.

**`_applySelectedSpoolsData(spoolsData)`**

Show the selected spools in the sidebar.

**Parameters**

- `spoolsData` (Array&lt;Object&gt;): Spool per tool.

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

**`_buildRemainingText(spoolItem)`**

Build the remaining filament text of a spool.

**Parameters**

- `spoolItem` (Object): Spool.

**Returns (string):** Text.

**`remainingText(spoolItem)`**

Remaining weight and length of a spool, such as `(587.5g, 196980mm)`.

**Parameters**

- `spoolItem` (Object): SpoolItem.

**Returns (string):** Text.

**`_isLengthAttribute(attribute)`**

Check whether a tooltip attribute is a length.

**Parameters**

- `attribute` (string): Attribute name.

**Returns (boolean):** True for lengths.

**`_isWeightAttribute(attribute)`**

Check whether a tooltip attribute is a weight.

**Parameters**

- `attribute` (string): Attribute name.

**Returns (boolean):** True for weights.

**`_formatTooltipAttribute(rawValue, attribute, fallbackUnit)`**

Format a tooltip value according to its attribute.

**Parameters**

- `rawValue` (any): Value.
- `attribute` (string): Attribute name.
- `fallback` (string): Text for missing values.

**Returns (string):** Text.

**`buildTooltipForSpoolItem(spoolItem, textPrefix, attribute, unit, textPrefix2, attribute2, unit2)`**

Tooltip with one or two attributes of a spool.

**`_currentSpoolInTool(toolIndex)`**

Return the spool selected for a tool.

**Parameters**

- `toolIndex` (number): Tool index.

**Returns (?Object):** Spool, or null.

**`_findToolHoldingSpool(databaseId)`**

Return the tool a spool is selected for.

**Parameters**

- `databaseId` (number): Spool id.

**Returns (number):** Tool index, or -1.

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

**`_notifySchemeUpgradeNeeded()`**

Tell the user that the database schema is outdated.

**`addNewSpool()`**

Opens the classic edit dialog for a new spool.

**`addNewSpoolViaWizard()`**

Guided alternative to the dialog above, reached through the dropdown next to "+ Add Spool".

**`_showU1RfidUnknownTagPopUp(data)`**

Offer to assign an unknown tag read by the U1 to a spool.

**Parameters**

- `data` (Object): Tag data.

**`_openSpoolToAssignU1Tag(toolIndex, selectedSpool, tagEntry)`**

Open the spool dialog to assign a U1 tag.

**Parameters**

- `toolIndex` (number): Tool index.
- `selectedSpool` (?Object): Spool to assign the tag to.
- `data` (Object): Tag data.

**`_showU1RfidSelectionPopUp(data)`**

Show which spool the U1 selected from its tag.

**Parameters**

- `data` (Object): Selection data.

**`generateInventoryReport(reportFormat)`**

Downloads an inventory report (pdf/csv/xlsx) honoring the current tab filter/sort state.

</details>

#### `TableAttributeVisibility()`

Visibility of the spool table columns.

<details>
<summary>Members (20)</summary>

**`initTableVisibilities()`**

Restores the table's visible columns from the browser storage.

**`assignVisibility(attributeName)`**

Load the visibility of a table column, default visible.

**Parameters**

- `attributeName` (string): Column attribute.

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

**`newStartPrintFunction()`**

Replacement of the print button action: check the spools before printing.

**`buildSpoolLabel(item, withToolPrefix)`**

Build the label of a spool in a warning.

**Parameters**

- `item` (Object): Warning item.
- `[withToolPrefix]` (boolean): Prefix the tool index.

**Returns (string):** Label.

**`askNoSpoolSelected()`**

Ask whether to print although tools have no spool.

**Returns (Promise&lt;boolean&gt;):** True to go on.

**`askFilamentNotEnough()`**

Ask whether to print although a spool has too little filament.

**Returns (Promise&lt;boolean&gt;):** True to go on.

**`askReminderSpoolSelection()`**

Remind the user to check the selected spools.

**Returns (Promise&lt;boolean&gt;):** True to go on.

**`api_getSelectedSpoolInformations()`**

////////////////////////////////////////////////////////////////////////////////////// PUBLIC VIEWMODEL - APIs
e.g. for CostEstaminator-Plugin

**`onStartup()`**

Replace the filament view once OctoPrint has started.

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

**`_showQRCodeSelectionPopUp(status, spoolData)`**

Show the result of a spool selection by QR code.

**Parameters**

- `status` (string): Selection status.
- `spoolData` (?Object): Selected spool.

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
<summary>Members (16)</summary>

**`_evalFilter(allItems, selectedItems)`**

Return ["all"] if every item is selected, else the selected items.

**Parameters**

- `allItems` (Array): All items.
- `selectedItems` (Array): Selected items.

**Returns (Array):** Filter values.

**`buildTableQuery()`**

Builds the query object describing the current sort/filter state.
Reused by the table loader and by external consumers (e.g. inventory report export).

**`_loadItems()`**

Load the current table page, unless loading is disabled.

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
<summary>Members (7)</summary>

**`create(container, options)`**

Creates a picker inside the given container.

**Parameters**

- `container` (HTMLElement|jQuery|string): element (or selector) the picker is rendered into
- `[options]` (Object): { initialColor: "#rrggbb" }

**Returns (Object):** { selectedColor: ko.observable, destroy: function }

**`buildSlider(label, max)`**

Build a labelled slider of the color picker.

**Parameters**

- `label` (string): Label.
- `max` (number): Maximum value.

**Returns (Object):** Row and input elements.

**`renderColor(hexValue, options)`**

Show a color in the picker's swatch, hex input and sliders.

**Parameters**

- `hexValue` (string): Color.
- `[options]` (Object): \`skipHexInput\`, \`skipSliders\`.

**`commitColor(hexValue, renderOptions)`**

Take a color: normalize it, show it and pass it to the observable.

**Parameters**

- `hexValue` (string): Color.
- `[renderOptions]` (Object): Options for renderColor.

**`closeMenu()`**

Close the color picker menu.

**`onSliderInput()`**

Take the color set with the HSL sliders.

**`destroy()`**

Removes the picker, its document handlers and the color subscription.

</details>

### `octoprint_SpoolManagerExtended/static/js/common/constants.js`

Defined without specifier to be globally accessible

### `octoprint_SpoolManagerExtended/static/js/common/dialogs.js`

Defined without specifier to be globally accessible

<details>
<summary>Members (10)</summary>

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

**`settle(value)`**

Resolve the dialog's promise once.

**Parameters**

- `value` (any): Result.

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
<summary>Members (42)</summary>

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

**`setIfPresent(fieldName, value)`**

Set a spool field unless the tag value is empty.

**Parameters**

- `fieldName` (string): Field.
- `value` (any): Tag value.

**`applyTagFieldsToSpoolItem(spoolItem, fields, uid, rfidTagKey, options)`**

Applies vendor tag fields (from POST /octoscale/readTag) onto a spool item.

Sibling of applyToSpoolItem above, and deliberately not a rewrite of it: that one
takes the Snapmaker U1's own metadata keys (HOTEND_MAX_TEMP, RGB_1, ...), this one
takes the flat camelCase field names the backend already speaks - the same names
_buildFullSpoolPayload() writes to a tag. Same "suggestion, not a takeover" rule:
only fields the tag actually carries are written, nothing is ever cleared.

**`setIfPresent(fieldName, value)`**

Set a spool field unless the tag value is empty.

**Parameters**

- `fieldName` (string): Field.
- `value` (any): Tag value.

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

**`isSelected(key)`**

Check whether a field is in the selected list.

**Parameters**

- `key` (string): Field.

**Returns (boolean):** True if selected.

**`isSelected(key)`**

Check whether a field is selected in the selection map.

**Parameters**

- `key` (string): Field.

**Returns (boolean):** True if selected.

**`setIfSelected(fieldName, value)`**

Set a spool field if it is selected and the tag value is not empty.

**Parameters**

- `fieldName` (string): Field.
- `value` (any): Tag value.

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

### `octoprint_SpoolManagerExtended/static/js/settings_help.js`

"?" help icons in the settings. This file and css/settings_help.css are the same in
all of Ajimaru's plugins except for the prefix, which keeps plugins with different
versions of it from getting in each other's way. The icons come from the help()
macro at the top of the settings template.

<details>
<summary>Members (4)</summary>

**`getBubble()`**

Return the bubble that shows the help text, creating it on first use. It sits in
the body, so neither the dialog's scroll area nor a dimmed section affects it.

**Returns (HTMLElement):** The bubble.

**`placeBubble(icon)`**

Place the bubble above an icon, or below it without enough room above, and keep it
inside the window.

**Parameters**

- `icon` (HTMLElement): The icon whose help is shown.

**`hideHelp()`**

Hide the bubble.

**`showHelp(icon)`**

Show the help text of an icon.

**Parameters**

- `icon` (HTMLElement): The hovered, focused or tapped icon.

</details>
