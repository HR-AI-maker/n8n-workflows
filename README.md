🧠 Workflow Name: Auto Lead Categorization Workflow

This workflow is an automated lead categorization system built in n8n that integrates:

📊 Google Sheets — for lead data storage

⚙️ Conditional Logic (If Node) — for categorizing leads based on price

🔄 Set & Update Nodes — for tagging leads and updating records automatically

🔗 Merge Nodes — for combining workflow branches

It acts as an AI-assisted workflow that automatically tags new leads as High-Priority or Medium/Low Priority and updates the Google Sheet without manual intervention.

⚙️ Node-by-Node Breakdown
1️⃣ Google Sheets Trigger

Type: n8n-nodes-base.googleSheetsTrigger
Purpose: Entry point of the workflow. Triggers whenever a new row is added in the leads spreadsheet.

Example:

A new lead is added with Name, Email, Price, and Message → Workflow starts automatically

2️⃣ Categories by Price

Type: n8n-nodes-base.if
Purpose: Conditional logic that evaluates the Price field of the lead.

Logic:

Price > 1000 → High-Priority

Price <= 1000 → Medium/Low Priority

3️⃣ High-Priority Assignment

Type: n8n-nodes-base.set
Purpose: Assigns the Category field as High-Priority for leads above 1000.

Example:

Price = 1200 → Category automatically set to High-Priority

4️⃣ Medium/Low Priority Assignment

Type: n8n-nodes-base.set
Purpose: Assigns the Category field as Medium/Low for leads with price ≤ 1000.

Example:

Price = 800 → Category automatically set to Medium/Low Priority

5️⃣ Update Row in Sheet

Type: n8n-nodes-base.googleSheets
Purpose: Updates the lead row in Google Sheets with the assigned Category and maintains other details (Name, Email, Price, Message, Status).

Example:

Lead: {Name: John, Email: john@mail.com, Price: 1200}

Category assigned automatically → Google Sheet updated

6️⃣ Merge Nodes

Type: n8n-nodes-base.merge
Purpose: Combines multiple workflow paths (High-Priority & Medium/Low Priority) back into a single workflow branch to continue processing or logging.

🔗 Workflow Logic Flow
💬 Google Sheets Trigger
      ↓
🧠 Categories by Price
     ├── High-Priority → Set Node → Update Row → Merge
     └── Medium/Low Priority → Set Node → Update Row → Merge

🚀 Key Benefits
Feature	Benefit
🧠 Automated Lead Categorization	No manual sorting needed — leads categorized instantly
📊 Google Sheets Integration	Centralized access and real-time updates
⚙️ Conditional Logic	Automatically applies rules based on Price
🔄 Auto Row Update	Updates lead data in the sheet without manual work
🧩 Merge Nodes	Combines workflow paths for smooth execution
⚙️ No-Code Build	Entire workflow created visually in n8n
💡 Real-World Use Cases

Sales Team Efficiency: Automatically prioritize leads based on potential revenue

CRM Automation: Tag and update leads without manual intervention

Lead Management: Maintain organized sheets for better follow-up and reporting

Scalable Automation: Can be extended with email notifications or Slack alerts

🏁 Summary

✅ What it does: Categorizes new leads automatically based on Price, updates Google Sheets with the assigned category, and maintains all other lead details.
✅ How it helps: Saves time, prevents manual errors, and ensures leads are prioritized correctly.
✅ Big Picture: A simple yet powerful no-code automation for lead management in sales workflows 🚀
