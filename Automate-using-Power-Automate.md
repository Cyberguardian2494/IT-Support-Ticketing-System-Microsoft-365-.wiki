### Build Power Automate Flow

1. Go to [Power Automate](https://flow.microsoft.com) and create a new **Automated Cloud Flow**
2. Choose **“When a new response is submitted”** (Microsoft Forms) as trigger
3. Add **“Get response details”** step
4. Add **“Create item”** (SharePoint):
   - Map each Form field to its corresponding SharePoint column _(use the dynamic content)_
   - Generate unique `Ticket ID` using expression _concat('TKT-', guid())_
5. Add conditional steps for email notifications: _(use 'Send email V2')_
   - Send confirmation to requester email 
   - Notify assigned staff only if “Assigned To” field in the list is updated _(use version history to check for updation)_
   - Notify requester when the field "Status" is changed to 'Closed'
6. Add error handling and logging using Compose actions