# Salesforce IDP POC: Document Type Extraction via Flow + Prompt Builder

## Architecture Overview

```
File Upload → ContentVersion (created) → Record-Triggered Flow → Prompt Builder Template → Document Type Extracted → Custom Field Updated
```

**Key Objects:**
- `ContentVersion` — created automatically on every file upload in Salesforce
- `ContentDocument` — parent record linking versions

---

## Step-by-Step Implementation Plan

### Step 1: Enable Einstein AI / Prompt Builder Prerequisites

1. Go to **Setup → Einstein Setup** → Toggle **Turn on Einstein** (if not already enabled)
2. Go to **Setup → Einstein for Sales / Service** → Ensure generative AI features are enabled
3. Go to **Setup → Prompt Builder** → Confirm it's accessible
4. If on a Developer/Scratch org, ensure you have the **Einstein GPT** or **Einstein Generative AI** add-on license

> **Checkpoint:** You should be able to navigate to **Setup → Prompt Builder** and see the builder interface.

---

### Step 2: Create a Custom Field to Store Document Type

1. Go to **Setup → Object Manager → Content Version**
2. Click **Fields & Relationships → New**
3. Create field:
   - **Data Type:** Picklist (or Text if you prefer free-form)
   - **Field Label:** `Document Type`
   - **API Name:** `Document_Type__c`
   - **Picklist Values (if using Picklist):**
     - `Invoice`
     - `Contract`
     - `Resume`
     - `ID Proof`
     - `Bank Statement`
     - `Purchase Order`
     - `Other`
   - Add to relevant page layouts
4. Click **Save**

> **Checkpoint:** Navigate to a ContentVersion record and verify the `Document_Type__c` field is visible.

---

### Step 3: Create the Prompt Template in Prompt Builder

1. Go to **Setup → Prompt Builder → New Prompt Template**
2. Configure:
   - **Prompt Template Name:** `Classify Document Type`
   - **API Name:** `Classify_Document_Type`
   - **Template Type:** **Flex** (so it can be invoked from Flow)
   - **Related Object:** `Content Version`
3. In the prompt workspace, write the following prompt:

```
You are an intelligent document classifier. Based on the file name and description provided below, classify the document into exactly ONE of these categories:

- Invoice
- Contract
- Resume
- ID Proof
- Bank Statement
- Purchase Order
- Other

File Name: {!$Input:ContentVersion.Title}
File Extension: {!$Input:ContentVersion.FileExtension}
Description: {!$Input:ContentVersion.Description}

Respond with ONLY the document type category name. No explanation, no punctuation, just the category name.
```

4. **Merge Fields:** Use the resource picker on the right to insert:
   - `{!$Input:ContentVersion.Title}` — the file name
   - `{!$Input:ContentVersion.FileExtension}` — file type (pdf, docx, etc.)
   - `{!$Input:ContentVersion.Description}` — user-provided description (if any)
5. Click **Save** and then **Activate** the template

> **Checkpoint:** Template should show as "Active" in the Prompt Builder list view.

---

### Step 4: Build the Record-Triggered Flow

1. Go to **Setup → Flows → New Flow**
2. Select **Record-Triggered Flow**
3. Configure the trigger:
   - **Object:** `ContentVersion`
   - **Trigger:** `A record is created`
   - **Condition Requirements:** None (fire for every upload) — OR optionally add:
     - `IsLatest` equals `True` (to avoid re-processing older versions)
   - **Optimize for:** `Actions and Related Records`
   - **Run Flow:** Choose **Run Asynchronously** (recommended — prompt calls are callouts)

4. **Add Element: Action (Prompt Builder invocation)**
   - After the trigger, click **+** → **Action**
   - Search for your prompt template: `Classify_Document_Type`
   - It will appear under **Einstein AI** or **Prompt Templates** actions
   - Map the input:
     - **ContentVersion Record** → `{!$Record}` (the triggering record)
   - Store the output in a **Text variable:**
     - Variable Name: `varDocumentType`
     - Data Type: Text

5. **Add Element: Update Records**
   - Click **+** → **Update Records**
   - **How to Find Records:** Use the Content Version record that triggered the flow
   - **Record:** `{!$Record}`
   - **Set Field Values:**
     - Field: `Document_Type__c`
     - Value: `{!varDocumentType}`

6. **Flow Summary (visual):**

```
[Trigger: ContentVersion Created]
        |
        v
[Action: Invoke "Classify Document Type" Prompt Template]
        |
        v
[Update Records: Set Document_Type__c = varDocumentType]
```

7. Click **Save**:
   - **Flow Label:** `Classify Uploaded Document`
   - **API Name:** `Classify_Uploaded_Document`
8. Click **Activate**

> **Checkpoint:** Flow should appear as Active under Setup → Flows.

---

### Step 5: Test the End-to-End Flow

1. Navigate to any record (Account, Contact, Case, etc.) or go to the **Files** tab
2. Upload a test file — e.g., a file named `Invoice_Jan2026.pdf`
3. Wait 10-15 seconds (async flow processing)
4. Navigate to the **ContentVersion** record:
   - Go to **Files → Select the file → Details**
   - Or query via Developer Console:
     ```sql
     SELECT Title, Document_Type__c FROM ContentVersion WHERE Title LIKE '%Invoice%' ORDER BY CreatedDate DESC LIMIT 1
     ```
5. Verify `Document_Type__c` is populated with `Invoice`

**Test with multiple file types:**
| File Name                  | Expected Document Type |
|---------------------------|----------------------|
| `Invoice_Jan2026.pdf`     | Invoice              |
| `Employment_Contract.docx`| Contract             |
| `John_Doe_Resume.pdf`     | Resume               |
| `Passport_Scan.jpg`       | ID Proof             |
| `Bank_Stmt_Dec.pdf`       | Bank Statement       |
| `PO_12345.pdf`            | Purchase Order       |

---

### Step 6: Debug & Troubleshooting

If the flow doesn't fire or the field isn't populated:

1. **Check Flow runs:** Setup → Flows → Click on the flow → **View Flow Runs** (or check under Setup → Process Automation → Paused and Failed Flow Interviews)
2. **Debug mode:** Open the flow in Flow Builder → click **Debug** → simulate a ContentVersion record
3. **Check Einstein credits:** Setup → Einstein → verify you have API credits/calls remaining
4. **Async timing:** Since the flow runs async, give it 15-30 seconds before checking

---

## Known Limitations & Considerations

| Consideration | Detail |
|---|---|
| **File content not readable via merge fields** | Prompt Builder merge fields can access `Title`, `Description`, `FileExtension` — but NOT the binary file content. Classification is based on metadata only. |
| **For actual content extraction** | You would need Einstein Document Reader (OCR) or a custom Apex callout to an external AI service to read file contents. |
| **Prompt Builder credits** | Each invocation uses Einstein AI credits — monitor usage in Setup → Einstein. |
| **Async processing** | The flow runs asynchronously, so there's a slight delay between upload and classification. |
| **Bulk uploads** | If many files are uploaded at once, be mindful of governor limits and AI credit consumption. |

---

## Future Enhancements (Beyond POC)

- **Phase 2:** Use Einstein Document Reader to OCR the actual file content and feed it to the prompt for more accurate classification
- **Phase 3:** Extract key fields from the document (invoice number, amount, dates) using additional prompt templates
- **Phase 4:** Auto-link documents to relevant Salesforce records (e.g., link invoices to Opportunities)
