# Dataverse Account Data Validation & Automated Error Notification

## Project Overview
An automated Microsoft Power Automate cloud flow that ensures data quality in the **Microsoft Dataverse `Accounts`** table. Whenever an Account record is created or modified, the flow validates critical business fields (Email, Main Phone, City, and Taxpayer ID). If any required field is missing or invalid, the flow compiles all validation errors into a formatted HTML table and automatically notifies the user via email.

## How It Works (Flow Architecture)
1. **Trigger:** Fires whenever a row is **Added or Modified** in the Dataverse `Accounts` table (`Organization` scope).
2. **Data Extraction & Null Handling:** Captures `Email`, `Main Phone`, `Taxpayer ID`, and `City` using a `Compose` action, and applies `coalesce()` expressions to safely handle null/empty values (for Email and Taxpayer ID).
3. **Validation Rules Array:** Initializes an array variable (`MyCustomArray`) containing custom error messages paired with boolean validation flags (using `not()` and `empty()` expressions) for:
   * Valid Email
   * Main Phone
   * City
   * Valid Taxpayer ID
4. **Error Filtering:** Uses a **Filter array** action to keep only the validation rules where `flag` equals `true` (indicating a failed check).
5. **HTML Error Report:** Generates a clean **HTML table** containing only the relevant error messages from the filtered array.
6. **Conditional Notification:** Checks if the error list is empty using `length(...) is equal to 0`. If errors are found (**If no**), it triggers **Office 365 Outlook (`Send an email (V2)`)** with the subject *"False Account"* and the HTML table embedded in the email body.

## Key Expressions & Concepts Used
* `coalesce(triggerOutputs()?['body/emailaddress1'], ' ')` — Null-safe value extraction
* `empty()` / `not()` — Field presence and format validation
* `length()` — Checking if any validation errors occurred
* **Variables & Filter Array** — Dynamic rule evaluation without nested conditions
* **Create HTML table** — Clean, readable email reporting

## Technologies Used
* **Microsoft Power Automate** (Cloud Flow)
* **Microsoft Dataverse** (`Accounts` table)
* **Office 365 Outlook Connector**

## Flow Overview (Screenshots)
*(Πρόσθεσε εδώ τα 3 screenshots του flow αφού πρώτα ελέγξεις ότι δεν φαίνονται emails)*

## Flow Overview
<img width="317" height="299" alt="image" src="https://github.com/user-attachments/assets/33a29ed5-78ba-45a9-af04-affc9cb3c3d2" />
<img width="278" height="395" alt="image" src="https://github.com/user-attachments/assets/6ec76f00-f4d7-4bcb-86cc-932e34ac214e" />
<img width="340" height="374" alt="image" src="https://github.com/user-attachments/assets/28180352-50b3-4289-8924-d8cfec079e07" />
