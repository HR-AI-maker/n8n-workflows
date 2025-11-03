# 🧠 Auto Lead Categorization Workflow

An **automated lead categorization system** built in **n8n** that intelligently classifies new leads based on their price and updates Google Sheets automatically — no manual tagging needed.

---

## 🧩 Integrations Used

- 📊 **Google Sheets** – for lead data storage  
- ⚙️ **Conditional Logic (If Node)** – for categorizing leads by price  
- 🧱 **Set & Update Nodes** – for tagging and updating records  
- 🔗 **Merge Nodes** – for combining workflow branches  

This workflow acts like a **virtual assistant** for your sales team — automatically tagging leads as **High Priority** or **Medium/Low Priority** inside your Google Sheet.

---

## ⚙️ Node-by-Node Breakdown

### 1️⃣ Google Sheets Trigger  
**Type:** `n8n-nodes-base.googleSheetsTrigger`  
**Role:** Entry point of the workflow. It triggers automatically whenever a new row (lead) is added to your Google Sheet.

💡 **Example:**  
A new lead is added with Name, Email, Price, and Message → Workflow activates instantly.

---

### 2️⃣ Categories by Price  
**Type:** `n8n-nodes-base.if`  
**Role:** Checks the lead’s **Price** to determine the priority level.

🧠 **Logic:**  
- If `Price > 1000` → High Priority  
- Else → Medium/Low Priority  

---

### 3️⃣ High Priority Assignment  
**Type:** `n8n-nodes-base.set`  
**Role:** Assigns the **Category** field as `High-Priority` for high-value leads.  

💡 **Example:**  
`Price = 1200 → Category = High Priority`

---

### 4️⃣ Medium/Low Priority Assignment  
**Type:** `n8n-nodes-base.set`  
**Role:** Assigns the **Category** field as `Medium/Low Priority` for smaller deals.  

💡 **Example:**  
`Price = 800 → Category = Medium/Low`

---

### 5️⃣ Update Row in Google Sheets  
**Type:** `n8n-nodes-base.googleSheets`  
**Role:** Updates the lead record with the assigned category and maintains all other fields (Name, Email, Price, Message, Status).  

💡 **Example:**  
`{ Name: John, Email: john@mail.com, Price: 1200 } → Category: High Priority`

---

### 6️⃣ Merge Nodes  
**Type:** `n8n-nodes-base.merge`  
**Role:** Combines both branches (High & Low Priority) back into one unified workflow stream.

---

## 🔗 Workflow Logic Flow

```text
💬 Google Sheets Trigger
       ↓
⚙️ Categories by Price
     ├── High Priority → Set Node → Update Row → Merge
     └── Medium/Low Priority → Set Node → Update Row → Merge
