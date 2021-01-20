What does the v1 of Networking Reminder Script do?
* It will remind you when to keep in touch with people from your professional network.
* On the 1st of every month at 8:00 AM it will send you an email with a list of people in your professional network that you haven't talked to in over 6 months.

Step by Step Instructions for Networking Google Sheet v1
1. Create a copy of the [Professional Networking_v1](https://docs.google.com/spreadsheets/d/13aMgFHIjJISqFHwXaRlLZIic_hD32INOowbxwIWZQCc/copy) Google Sheet and Save it to your Google Drive 
2. Click on Tools > Script Editor
3. Go to line 15 of the code and enter your email where you see `var recipient = "youremail@email.com";` Put your email in the quote marks.
4. Save the file by clicking the CMD+S (Mac) or Ctrl+S (PC)
5. Then go to the toolbar and select **Run**
6. This will create an Event Trigger that will run on the 1st of every month at 8:00 AM ish.
7. Now it is time to enter in **Names, Date of Last Contact, and Company** of people in your professional network. Don't worry about Days Since Last Contact the sheet will fill that in automatically when it runs on the 1st of the month.