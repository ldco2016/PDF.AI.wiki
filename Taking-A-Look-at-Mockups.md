![](https://private-user-images.githubusercontent.com/13081018/351402704-10aeb110-97f8-41ab-8ac9-2b0e49784321.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE3NTEwMTksIm5iZiI6MTcyMTc1MDcxOSwicGF0aCI6Ii8xMzA4MTAxOC8zNTE0MDI3MDQtMTBhZWIxMTAtOTdmOC00MWFiLThhYzktMmIwZTQ5Nzg0MzIxLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzIzVDE2MDUxOVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTEyNDVjMGFmNWE5OTc5MzY5ZTRhMzY0MDhiNjMxMjhiOWNkM2E0MDVmMzQ0YTQ2MzI4MzVmZTRlMGI5MzgwMjUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.u47lfaVzOipYrOag48z0CWamVI7OfQB1izh9_dOHIvI)

This is a web application, so we are going to be running a server on our terminal and access our application on the browser. This application will have full authentication, so when a user comes to our app we will ask them to sign in or sign up to our app and once they have done so, they are going to see a dashboard of sorts with a list of all the pdf documents they have uploaded in the past.

![](https://private-user-images.githubusercontent.com/13081018/351403739-ccef1b87-3387-431a-ba6d-a97e83c57fcb.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE3NTEyMzAsIm5iZiI6MTcyMTc1MDkzMCwicGF0aCI6Ii8xMzA4MTAxOC8zNTE0MDM3MzktY2NlZjFiODctMzM4Ny00MzFhLWJhNmQtYTk3ZTgzYzU3ZmNiLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzIzVDE2MDg1MFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTU4NGZmOTk2MmNiNzUwN2I2MTQ4NzEzZTE3MmQ3OWNiM2QzODEzYTkxYjJjMWNkMmRlN2RiNTIyMTcyYWNmYWYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.P-k_LOJAn_Hpd-mFZX9319lf0Xkyj1vl6BvjftD8yDc)

We show the name of all the pdf documents they have uploaded, the id and the link to go and view that particular pdf. If the user wants to upload a new pdf they will click on the new button and it will take them to the form you see on the right.

If a user clicks on "Choose File", we show a Dialog that says "select a pdf to upload", they will select a pdf on their computer and click on submit and that will load the pdf to our server. When the user decides to click on the "View" link of one of their pdfs it will take them to the main page of our entire application, the real main interface:
![](https://private-user-images.githubusercontent.com/13081018/351404744-84eeed73-be4c-4b9f-a3eb-f7aa87a95144.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE3NTE0MjcsIm5iZiI6MTcyMTc1MTEyNywicGF0aCI6Ii8xMzA4MTAxOC8zNTE0MDQ3NDQtODRlZWVkNzMtYmU0Yy00YjlmLWEzZWItZjdhYTg3YTk1MTQ0LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzIzVDE2MTIwN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTc0YjgwMmVhZjI3NzEwNzQ2Y2ZjYzhjZTU1YTJhMzczOTk1ZTA3NzlkZmIzYTI5NTZhZDUwZmI2NmJiMjZjZTgmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.VNEllWHeESDibD2ZCaWEY8XvBz5qy55aQmNmZhFKhZM)

This is the pdf document the user uploaded which is about transistors. 

Once a user is viewing a pdf they will be able to use the chat interface on the left hand side and as they ask questions we take those questions to the backend server and generate a response. When they get the response they can like or dislike and have multiple running conversations for a pdf. They might want a new line of questioning. They will be able to look at the history of their pdf that shows the list of all previous conversations.

At first glance, this seems small but there are interesting challenges and an extra feature or two not in these mock ups.

This app is production ready, no short cuts take it. You can deploy this online and have a good number of users. With production-ready app comes complexity.





