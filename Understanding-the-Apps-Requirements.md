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

![](https://private-user-images.githubusercontent.com/13081018/358684413-a8605794-3626-46da-93b0-24393af860b0.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjM4MzUxODEsIm5iZiI6MTcyMzgzNDg4MSwicGF0aCI6Ii8xMzA4MTAxOC8zNTg2ODQ0MTMtYTg2MDU3OTQtMzYyNi00NmRhLTkzYjAtMjQzOTNhZjg2MGIwLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MTYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODE2VDE5MDEyMVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTRjOTEzZTM3YjNlZWYzZjgxYWVmODAxMjBjNjNjMTU0M2ZjM2Y5ODZiNjgzYmJiZDIwZWFjOTIwYmY3ZDc5N2MmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.HiF3-jYEre1DFt4bN3fr-kJsF6PqxAICM1B6e_yju4Q)

The user should be able to look at the left hand menu and see many previous conversations that they had with the chat application. Within the conversation there might be many messages. The UI aspect exists as of this writing but the backend does not yet exist.

When I say persist, I want to have the ability to have a user leave the page, close the browser and come back in the future and still see the list of messages just like how the ChatGPT interface works.

These messages are going to be used outside of the context of Langchain or language models. What do I mean? When I come to the page I want to be able to access the list of messages without using anything related to langchain as langchain is mostly text generation.

The final big requirement:
Some user messages are going to be unclear or refer to previous messages in the conversation. If I don't have previous messages, asking "how much?" is meaningless, there is no context. So whatever text generation solution must have support for previous messages and thats a case for memory.

#### Requirements
- Document retrieval needs to be scoped to a particular PDF
- Needs to organize and persist messages + conversations so they can be used by both web + chat
- Need to handle vague user messages (This is deceptively challenging)



