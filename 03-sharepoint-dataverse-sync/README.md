# Two-Way SharePoint & Dataverse Document Sync

## Project Overview
An enterprise-style Power Automate solution consisting of **two coordinated Cloud Flows** (`SyncFromDate` and `UrlSync`) that synchronize documents between a source **SharePoint** library (`Documents/MallsImport`), a **Microsoft Dataverse** metadata table (`DataverseTable`), and a destination **SharePoint** library (`SyncProject`), complete with automated URL feedback and error handling.

## Solution Architecture

### Flow 1: `SyncFromDate` (Documents → Dataverse → SyncProject)
1. **Manual Trigger with Date Input:** Accepts a `Since` date parameter to retrieve only files modified after that date from `/Shared Documents/MallsImport`.
2. **Dataverse Upsert via HTTP API:** Uses **`Invoke an HTTP request` (Microsoft Entra ID)** with a **`PATCH`** request against the Dataverse Web API (`/api/data/v9.2/mel_dataversetables(mel_filekey=...)`) to create or update the metadata record (`name`, `filetype`, `folder`, `destinationpath`, `sourcecreateddate`, `sourcemodifiedby`, `sourcemodifieddate`, `sourcefileurl`).
3. **File Synchronization (Create or Update):** Fetches the file content (`Get file content`), checks if the file already exists in `SyncProject`, and either **updates** the existing file and its properties or **creates** a new one with the Dataverse `FileKey` and metadata linked.
4. **Error Handling (`SyncFailed` Flag):** Tracks failures using a boolean variable (`SyncFailed`). If an update or creation step fails, the flow logs a composed error message and updates the corresponding Dataverse row accordingly.

### Flow 2: `UrlSync` (SyncProject → Dataverse)
1. **Automated Trigger:** Fires whenever a file is **created or modified (properties only)** in the `SyncProject` library.
2. **Dataverse Record Lookup:** Queries `DataverseTable` (`List rows`, `Row count: 1`) using an OData filter to locate the matching record by its shared ID/key.
3. **Conditional Update (`Needs Update`):** Checks if a matching record exists (`length(...) > 0`) and whether the stored URL or sync status differs from the current file link.
4. **Feedback Sync:** Updates the **`SyncProjectURL`** field (and status) in Dataverse, with an error-feedback compose step configured on failure.

## Key Technical Highlights
* **Direct Dataverse Web API Integration:** `PATCH` upsert pattern using `HTTP with Microsoft Entra ID (preauthorized)` and `Prefer: return=representation`.
* **Idempotent File Sync:** Clean `Create or Update` branching prevents duplicate files in SharePoint.
* **Custom Error Handling:** Run-after failure branches with boolean state tracking (`SyncFailed`).
* **Two-Flow Decoupled Architecture:** Separates batch/date-based ingestion from event-driven URL synchronization.

## Solution Components
* **Cloud Flows:** `SyncFromDate`, `UrlSync`
* **Dataverse:** `DataverseTable` (`mel_dataversetable`), `SyncStatus` choice (`mel_syncstatus`)
* **Connectors:** SharePoint, Microsoft Dataverse, HTTP with Microsoft Entra ID (preauthorized)

## Flow Diagrams
<img width="564" height="386" alt="Στιγμιότυπο οθόνης 2026-12-21 164208" src="https://github.com/user-attachments/assets/9ad4e192-8197-408f-ba5f-982970e23eef" />

<img width="259" height="409" alt="Στιγμιότυπο οθόνης 2026-12-21 164247" src="https://github.com/user-attachments/assets/129f1139-c324-41f7-bcab-652b44616cdb" />

<img width="511" height="385" alt="Στιγμιότυπο οθόνης 2026-12-21 164316" src="https://github.com/user-attachments/assets/8def5306-cd47-4cc3-a245-d43b219b5eba" />

<img width="531" height="389" alt="Στιγμιότυπο οθόνης 2026-12-21 164339" src="https://github.com/user-attachments/assets/39e4950c-a932-4e45-b135-c30d1dd6453e" />

<img width="565" height="401" alt="Στιγμιότυπο οθόνης 2026-12-21 164402" src="https://github.com/user-attachments/assets/ce949d3c-e365-4d1f-a32a-783d0d8ac19d" />

<img width="343" height="325" alt="image" src="https://github.com/user-attachments/assets/e42fce73-fe54-467a-bb19-11a445087c93" />
<img width="626" height="403" alt="image" src="https://github.com/user-attachments/assets/ccd4bc9c-aa1a-4ecf-b0e8-13012aa70ddc" />
