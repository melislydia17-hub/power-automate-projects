# Email-to-Dataverse Automation with PDF Attachment Handling

## Project Overview
An automated Microsoft Power Automate cloud flow that monitors incoming emails in **Office 365 Outlook**, matches the sender against existing **Microsoft Dataverse `Accounts`**, logs the email as a Dataverse **`Email Messages`** activity, and selectively extracts and stores **PDF attachments**.

## How It Works (Flow Architecture)
1. **Trigger:** Fires when a new email arrives in the `Inbox` (`When a new email arrives (V3)`).
2. **Sender Lookup (OData Query):** Queries the Dataverse `Accounts` table using `List rows` filtered by `emailaddress1 eq '<From>'` (`Row count: 1`) and extracts the Account ID using a `first()` expression.
3. **Log Email Activity:** Creates a new record in the Dataverse **`Email Messages`** table, dynamically mapping the `To` and `From` activity parties to `accounts(<AccountID>)`, and captures the resulting `activityid`.
4. **PDF Attachment Filtering:** Iterates through all email attachments (`Apply to each`) and uses a `Condition` to process **only `.pdf` files** (`ends with pdf`).
5. **Attachment Extraction & Storage:**
   * Retrieves the file using **`Get Attachment (V2)`** and converts its content bytes with `string()`.
   * Uploads the PDF directly to the `Email Attachments` file column on the **`Email Messages`** row (`Upload a file or an image`).
   * Adds a linked record to the Dataverse **`Attachments`** table referencing the created email (`/emails(<activityid>)`).

## Technologies Used
* **Microsoft Power Automate** (Cloud Flow)
* **Microsoft Dataverse** (`Accounts`, `Email Messages`, `Attachments`)
* **Office 365 Outlook Connector**

## Flow Overview
*(Ανεβάστε εδώ τα 2 screenshots)*
## Flow Overview
<img width="377" height="412" alt="image" src="https://github.com/user-attachments/assets/cbc75947-ef78-40dd-a81c-8b51b66e5d6c" />
<img width="367" height="382" alt="image" src="https://github.com/user-attachments/assets/0fb633df-e1da-4fea-a26e-dff0f2d77784" />
<img width="562" height="415" alt="image" src="https://github.com/user-attachments/assets/4cf18e0c-d48b-4399-9cc6-4fff7afc22ed" />
<img width="422" height="418" alt="image" src="https://github.com/user-attachments/assets/5485701e-1af9-4faa-b62f-047c52dd29ae" />

