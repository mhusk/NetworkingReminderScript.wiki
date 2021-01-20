What does the v1 of Networking Reminder Script do?
* It will remind you when to keep in touch with people from your professional network.
* On the 1st of every month at 8:00 AM it will send you an email with a list of people in your professional network that you haven't talked to in over 6 months.

Step by Step Instructions for Networking Google Sheet v1
1. Create a copy of the [Professional Networking_v1](https://docs.google.com/spreadsheets/d/13aMgFHIjJISqFHwXaRlLZIic_hD32INOowbxwIWZQCc/copy) Google Sheet and Save it to your Google Drive
2. Copy the link to this Google Sheet (you will need it later) 
3. Click on Tools > Script Editor
4. Go to line 15 of the code and enter your email where you see `var recipient = "youremail@email.com";` Put your email in the quote marks.
5. Go to line 48 and paste the link that you copied in Step 2 into the area in the code that says `var googleSheet = "enter your google sheet link here"`
6. Save the file by clicking the CMD+S (Mac) or Ctrl+S (PC)
7. Then go to the toolbar and select **Run**

You will get a message saying it needs to review permissions. Click **Advanced** and then **Allow**

7. This will create an Event Trigger that will run on the 1st of every month at 8:00 AM ish.
8. Now it is time to enter in **Names, Date of Last Contact, and Company** of people in your professional network. Don't worry about Days Since Last Contact the sheet will fill that in automatically when it runs on the 1st of the month.

![image](https://user-images.githubusercontent.com/40217812/105241929-f6fe6f80-5b3b-11eb-9193-d32ef5fcdf8d.png)

9. If you want to see what an email will look like you can go to the toolbar and select **EmailReminder** and then select **Run**

![image](https://user-images.githubusercontent.com/40217812/105244723-ec91a500-5b3e-11eb-994c-1476bb903e44.png)


10. You should get an email that looks something like this:

![image](https://user-images.githubusercontent.com/40217812/105245072-62960c00-5b3f-11eb-8b95-f60b3d383305.png)


