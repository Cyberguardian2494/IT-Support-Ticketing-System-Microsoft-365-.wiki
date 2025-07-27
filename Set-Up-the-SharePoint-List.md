### Set Up the SharePoint List (Ticket Tracker)

1. Create a dedicated SharePoint site "IT support Hub"
2. Add owners and members
3. Open your SharePoint site and create a **Custom List** named “IT Ticket Tracker”
2. Add the following columns:
   | Column Name       | Type         | Notes                                         |
   |-------------------|--------------|-----------------------------------------------|
   | Ticket ID         | Text         | Auto-generated using Power Automate           |
   | Requester Name    | Text         | From Forms                                    |
   | Email Address     | Text         | From Forms                                    |
   | Issue Category    | Choice       | Match Form choices                            |
   | Issue Description | Multiple Lines of Text | Full details                        |
   | Status            | Choice       | e.g., New, In Progress, Closed                |
   | Assigned To       | Person       | Editable by staff                             |
   | Submission Date   | Date         | Created by Flow                               |
3. Enable version history and customize default views:
   - Group by Status
   - Order by Submission Date descending
   - Create custom views for 'Stale Tickets'