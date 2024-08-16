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
![](
