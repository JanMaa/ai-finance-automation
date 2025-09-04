# Finance Automation with n8n

## 📌 Overview
This project automates invoice processing and finance updates using **n8n**, integrating Google Drive, Xero, Google Sheets, and OpenAI.  

The workflow extracts details from uploaded invoices, validates them, creates or updates contacts and invoices in Xero, and logs transactions for record-keeping.  

---

## ⚙️ Workflow

**Workflow Diagram:**  
![Finance Automation Workflow](finance_automation.png)

**Steps:**  
1. **Google Drive Trigger** → Fires when a new invoice PDF is uploaded.  
2. **Download File** → Retrieves the uploaded invoice.  
3. **PDF Parser** → Extracts text content from the PDF.  
4. **LLM Content Extractor** → Uses OpenAI + Structured Output Parser to standardize invoice data.  
5. **Split Out** → Breaks invoice data into line items.  
6. **Xero Integration**:  
   - **Create Contact** if missing.  
   - **Create Invoice** with extracted details.  
7. **Google Sheets** → Logs all transactions for bookkeeping.  

---

## 📂 Project Structure
```
/project-root
  ├── workflows/
  │   └── finance_automation.png
  ├── README.md
```

---

## 🛠️ Requirements
- **n8n** (latest version)  
- **Google Drive API** (for invoice uploads)  
- **Google Sheets API** (for logging transactions)  
- **Xero API** (for contacts & invoices)  
- **OpenAI API** (for LLM-based extraction)  

---

## 🚀 Setup & Installation
1. Install and configure **n8n**.  
2. Connect required credentials in n8n:  
   - Google Drive  
   - Google Sheets  
   - Xero  
   - OpenAI  
3. Import workflow into n8n.  
4. Update environment variables with API keys.  
5. Upload an invoice PDF to Google Drive to trigger automation.  

---

## 📖 Usage
- Upload an invoice PDF → workflow triggers automatically.  
- Extracted and validated invoice data → pushed to Xero.  
- Transaction details → logged in Google Sheets.  

---

## ⚠️ Notes
- Ensure invoice PDFs are text-based (not scanned images) for reliable parsing.  
- API quotas and rate limits apply for Google, OpenAI, and Xero integrations.  
- Review extracted data before sending to Xero in production.  

---

✨ This workflow provides an **end-to-end automated finance pipeline** with AI-powered invoice parsing.
