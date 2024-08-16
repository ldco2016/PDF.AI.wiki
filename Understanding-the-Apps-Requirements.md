`build_chat()` 

We are going to write a ton of supporting code for this function.

What is the `build_chat()` function all about?

![](https://private-user-images.githubusercontent.com/13081018/358682871-30adb0fd-67a8-41b0-a9e0-54bd6cdbfd22.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjM4MzQ3NzksIm5iZiI6MTcyMzgzNDQ3OSwicGF0aCI6Ii8xMzA4MTAxOC8zNTg2ODI4NzEtMzBhZGIwZmQtNjdhOC00MWIwLWE5ZTAtNTRiZDZjZGJmZDIyLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MTYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODE2VDE4NTQzOVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTI1OWFmMmZlZjhlNDQyMTY5YWU1NDRhYzRmNzA0ZTQwNThjZjRlMTEyNjUyMDEzZTUxN2NjOGQ0ZTM4ZjIyOTQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.Rms5GAeIdO7qD9xtdBgJwhWtd-ACz0Wzau30q1wjpHg)

At some point in time a user will submit an input in the form of a question which will be received by **app.web** which will reach out to **app.chat** and call the `build_chat()` function to build up a chain to generate new text and send that back to the browser. So build and return a chain to be used by the web module, but why will this chain be so complicated?

It has to do with requirements.

We know that we will need something like the `RetrievalQA` chain, but is it really the right choice for this use case? No.

![](https://private-user-images.githubusercontent.com/13081018/358683828-7c7cd38a-d49d-4b27-a05d-8db0c49bcf18.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjM4MzUwMzAsIm5iZiI6MTcyMzgzNDczMCwicGF0aCI6Ii8xMzA4MTAxOC8zNTg2ODM4MjgtN2M3Y2QzOGEtZDQ5ZC00YjI3LWEwNWQtOGRiMGM0OWJjZjE4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MTYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODE2VDE4NTg1MFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTQ2MTczNWYxODQ4YzA2MWRlNTgwMzM3MmRkNDNiNjVkYjQ2MmU0YWFjYjdiYjkzNTQ4MzRiMjFjZjFhZjBiYjcmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.Ge2ZkjR62lyw9svxgY4xH1NI68HzaRXPoPdeiQH78Bs)

The intent is that we want to chat with a specific pdf so any document retrieval should come from the pdf that user is viewing. 

We want to scope the retrieval aspect and have many persisted conversations.

![](

The user should be able to look at the left hand menu and see many previous conversations that they had with the chat application.