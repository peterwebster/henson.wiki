This page details the stages through which each volume will go, with standardised file naming to avoid ambiguity.

Each numbered stage begins with a file at a certain stage of processing; some (where the stage will be lengthy) we create a working version (mostly stage 4).

This may seem rather involved, but it will help the management of data a great deal.

| Stage|  BeginsWith | Responsibility|Processing   |WorkingVersion   | FinalFile   |
|---|---|---|---|---|---|
| 1|| JS/PWi/KPH/HI| [optional] Checking Word transcription for accuracy (of text) || V00.docx|
|2| V00.docx  | PWe  | Convert Word to Word-like XML   |   | V00v1.xml   |
|3| V00v1.xml  | PWe   | Convert to editable XML (split files)   |   | V00v2.xml   |
|4| V00v2.xml | KPH/HI   | Format check, edit and markup  | V00v2_ed.xml   | V00v3.xml   |
|5| V00v3.xml | PWe | Automated checking of markup & queries raised || V00v4.xml|
|6| V00v4.xml|KPH/HI/PW|Resolve queries||V00v5.xml|
|7|V00v5.xml|JS/PWi|Review and approve||V00_FINAL.xml|

PWe then splits the files into daily components, and converts to TEI-compliant XML ready for ingest to the repository.