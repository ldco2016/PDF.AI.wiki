### Requirements
- Document retrieval needs to be scoped to a particular PDF
- Needs to organize and persist messages + conversations so they can be used by both web + chat
- Need to handle vague user messages (This is deceptively challenging)

#### Document retrieval needs to be scoped to a particular PDF
![](https://private-user-images.githubusercontent.com/13081018/358687987-b6a5f8a1-a958-4cb9-9411-b011d56426f9.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjM4MzU4NzcsIm5iZiI6MTcyMzgzNTU3NywicGF0aCI6Ii8xMzA4MTAxOC8zNTg2ODc5ODctYjZhNWY4YTEtYTk1OC00Y2I5LTk0MTEtYjAxMWQ1NjQyNmY5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MTYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODE2VDE5MTI1N1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTE2MjJmMDUyMzJhMTEyNzdmNjJkZjRlMGZiYzZkNDJhNTAyMzc5OTNkOWY4Y2VmZDllNzc4MmUyNjFjZTBmMzMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.kl5cUZ7klTRtv_sth7hv8Y6TC48IberZJq7w1GheZvI)

I will be making a Pinecone instance similar to a Chroma instance and eventually make use of a `RedundantFilterRetriever()`, but when we take our vector store and call that `as_retriever` function we are going to pass it the `search_kwargs` or keyword arguments. So if I do a filter of: `search_kwargs = { "filter": {"pdf_id": 123}}` and then apply an instance of the `retriever` I will only be looking for document with **metadata** of **pdf_id** and nothing else and thats how we are going to scope this search.

#### Needs to organize and persist messages + conversations so they can be used by both web + chat
There are a couple of ways to implement this:

#### Option 1
Store messages on the client (browser). Whenever user submits a question, send all messages over:
![](https://private-user-images.githubusercontent.com/13081018/358693880-c8924d08-a041-40b8-bf0f-f0e4883613ca.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjM4MzYzMjUsIm5iZiI6MTcyMzgzNjAyNSwicGF0aCI6Ii8xMzA4MTAxOC8zNTg2OTM4ODAtYzg5MjRkMDgtYTA0MS00MGI4LWJmMGYtZjBlNDg4MzYxM2NhLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MTYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODE2VDE5MjAyNVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTM5NDJlOWJhYmJiMjU3NDc4YTMwNmI2ODcyMGZkNTM4ZDRkNDEwN2RhNzFmNzc2MmI1MzI0NmU0YzhlY2RhY2MmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.qSEDlbDmgHsttzou-0a2a6xlOq3S726F0Fx3-9owMsE)

The messages would be received by the Python server and then be sent back to browser, thats essentially how OpenAI works. OpenAI does not persist messages, its the application that stores the messages.

Upside: Super easy to implement.
Downside: No Message persistence! If user refreshes the page, messages are lost.

So we say no to **Option 1**.

#### Option 2
Store messages on Python server in a `ChatBufferMemory`.
![](https://private-user-images.githubusercontent.com/13081018/358694541-76f5f85f-f7e6-4af9-acea-431a33ed2f9c.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjM4MzY1MTIsIm5iZiI6MTcyMzgzNjIxMiwicGF0aCI6Ii8xMzA4MTAxOC8zNTg2OTQ1NDEtNzZmNWY4NWYtZjdlNi00YWY5LWFjZWEtNDMxYTMzZWQyZjljLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MTYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODE2VDE5MjMzMlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWNmODhiZTY3MTY1Y2U0NDNiYWI5MzAyMzMzN2Q2NWJhMjI1YTIyYmI0OWUyMWFmMzgwNGYxZjdhN2RiYzMzYjcmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.vrLcN_9gS8qkxu0cV0knPdHE12eUSBUsW_ihhoihH9s)

The nice thing about this approach is that we are clearly building up a bunch of messages over time and even if we close the browser and come back later, the messages are stored inside that `ChatBufferMemory`.

Downside: **ChatBufferMemory stores messages in a list** in computer memory, RAM, if we restart server, all messages are lost. If we only create one instance of `ChatBufferMemory` then all users are sharing the same `ChatBufferMemory` so we would need an instance of `ChatBufferMemory` per user coming to the application.

Each conversation would need its own `ChatBufferMemory` but because the messages are not persisted, still not a good solution.

### Option 3
Store messages in a database
This is our solution. We are going to store the messages in a database.
![](https://private-user-images.githubusercontent.com/13081018/358695682-6e2871c3-b0b4-4155-b77c-99a0feae0ea2.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjM4MzY4NDMsIm5iZiI6MTcyMzgzNjU0MywicGF0aCI6Ii8xMzA4MTAxOC8zNTg2OTU2ODItNmUyODcxYzMtYjBiNC00MTU1LWI3N2MtOTlhMGZlYWUwZWEyLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MTYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODE2VDE5MjkwM1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTViMTMwMjY3YWM1YThmMDgyZGYxNmExNjVlNGViNjA5NTYyNzAwODE3ZGJlNmVmOWVhMTM1ODFiZTMzNjBhZjEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.Jeih9CbJdGTX_83wxB7YQuHooxitxSynys0Aks-4DDQ)
Inside the database is a list of messages and each message gets an id of the conversation the message belongs to, the content of that message, the role. 

Upsides:
**Easy to show a list of messages without involving memory, chains, etcetera.***
**Easy to make a custom memory to use the database** utilizing **CustomMemory**.

LangChain comes with classes specifically made for implementing Option 3.
![](https://private-user-images.githubusercontent.com/13081018/358696648-577fd854-127a-4076-83f7-c5f458e6858c.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjM4MzcxMzAsIm5iZiI6MTcyMzgzNjgzMCwicGF0aCI6Ii8xMzA4MTAxOC8zNTg2OTY2NDgtNTc3ZmQ4NTQtMTI3YS00MDc2LTgzZjctYzVmNDU4ZTY4NThjLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MTYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODE2VDE5MzM1MFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTcyNjM5OWU0NTY1YWM4MGQ1ODgwNTQwYTJlNjQzMjBhZTJhNzcwOGZkZGY4M2I2ZWM0MmNmOTJhMjdkZTEyN2MmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.hQvM68hmfnOh7RkH54-9hodjFs13J9cQw6-uDUcyg1s)

They are intended to store values in a database and use them in a chain, but I recommend not to use these classes in LangChain because its important as developers to understand the structures of data we are storing into a database and use of these classes make that hidden. It will not be immediately clear how that data is being stored. I personally wire this stuff up myself which makes my life way easier.



