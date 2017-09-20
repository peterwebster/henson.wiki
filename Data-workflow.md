This page details the stages through which each volume will go, with standardised file naming to avoid ambiguity.

Each numbered stage begins with a file at a certain stage of processing; some (where the stage will be lengthy) we create a working version (mostly stage 4).

This may seem rather involved, but it will help the management of data a great deal.

| Stage|  BeginsWith | Responsibility|Processing   |WorkingVersion   | FinalFile   |
|---|---|---|---|---|---|
| 1|| JS/PWi/KPH/HI| [optional] Checking Word transcription for accuracy (of text) || V00.docx|
|2a| V00.docx  | PWe  | Convert Word to Word-like XML   |   | V00v1.xml   |
|2b| V00v1.xml  | PWe   | Convert to editable XML (split files)   |   | dd-mm-yy_v2.xml   |
|3| dd-mm-yy_v2.xml | KPH/HI   | Format check, edit and markup  | [as convenient]   | dd-mm-yy_v3.xml   |
|4| dd-mm-yy_v3.xml | PWe | Automated checking of markup & queries raised || dd-mm-yy_v4.xml|
|5| dd-mm-yy_v4.xml|KPH/HI/PW|Resolve queries||dd-mm-yy_v5.xml|
|6| dd-mm-yy_v5.xml|JS/PWi|Review and approve||dd-mm-yy_FINAL.xml|

PWe then converts to TEI-compliant XML ready for ingest to the repository (stage 7).

On a shared Durham drive, we need therefore the following folders: Transcriptions; Stage1_Word; Stage2_to_markup; Stage3; Stage4 ; Stage5; Stage6; Stage7_to_ingest.  (In each case, the end product of each stage is stored in the correspondingly numbered folder.)  We also need one for our persons/organisations information, called Annotations.

As well as for research-related documents, the Dropbox folder will be the principal way of transferring files between Peter W and Durham, a whole volume at a time.