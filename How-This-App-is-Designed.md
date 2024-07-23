I have labeled some of the different files and folders inside this app in order to help explain how it is designed.

![](https://private-user-images.githubusercontent.com/13081018/351411723-b988dd38-8816-44b9-89db-05e63bd52aa1.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE3NTI1NTYsIm5iZiI6MTcyMTc1MjI1NiwicGF0aCI6Ii8xMzA4MTAxOC8zNTE0MTE3MjMtYjk4OGRkMzgtODgxNi00NGI5LTg5ZGItMDVlNjNiZDUyYWExLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzIzVDE2MzA1NlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWM5ZjFhOTlhMzg3NjQ1ZTJiODFiMDA4YmVmNWY0MGU2ODc4ZTYxYjBkNThhYzlmOWQ1NTQwMjI0NDZiMmI0ZTQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.N1wpOpBe2ycJsz-Ya7KuKyqPNvUui934EAQX_qaUYZo)

The two we will focus on is inside the app folder, which is `chat/` and `web/`. We will add a ton of code to the `chat/` for text generation and all this LangChain related stuff. We will define a ton of environment variables inside the `.env` file, but for the purposes of app security you will not have access to that file in this repository.

The goal of this application is the **app.chat** module. I will be adding a ton of code to it and then there is the **app.web** which is about web development.

I have designed these modules to interact with each other at specific functions: