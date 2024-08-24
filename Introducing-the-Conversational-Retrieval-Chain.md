### Requirements
- Document retrieval needs to be scoped to a particular PDF
- Need to organize and persist messages + conversations so they can be used by both web + chat.
- Need to handle vague user messages


#### A Reminder on How RetrievalQA Chain Works
![](https://private-user-images.githubusercontent.com/13081018/359932791-be7465c3-bc4a-4cb2-8ae2-28a2f75ed942.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjQyNDkzNTEsIm5iZiI6MTcyNDI0OTA1MSwicGF0aCI6Ii8xMzA4MTAxOC8zNTk5MzI3OTEtYmU3NDY1YzMtYmM0YS00Y2IyLThhZTItMjhhMmY3NWVkOTQyLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MjElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODIxVDE0MDQxMVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTE4NjQ5ZDQzZDMxODJjNzNiNWFlNGJjNTc1MTg1MWFkNDVkZmE4ZWE2NmFlZTM2MjQ4Y2ZhNzE2MTAzNzFjYjAmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.5AIJ25jGiDKD86igpbVOdNITIfOQTOM3cCjsrno7aJc)

Everything begins with a user asking a question. We take that question and turn it into an embedding and then do a similarity search with our retriever and get back a relevant document. Then take the users question and the most relevant document and put them into a prompt, feed that into our language model and then get back some output.

However, the downside to using a `RetrievalQA` chain is that it does not have memory. A **RetrievalQA** chain is designed for a single question and a single answer and its not supposed to be used in a conversational fashion, but we are building a conversational style app here.

Follow up questions that are vague and fed it into a **RetrievalQA** chain, the user would probably get back a response of "how much what?" or something like that, there is no memory of the previous question. Now LangChain is pretty hackable we could probably extend it and customize the **RetrievalQA** but even if we did...things get really interesting.

Maybe we asked a question and received a response and we have some memory and then we ask our follow up question of "how much?".

Imagine the process just covered above, we take that question and create an embedding out of it, do a similarity search and when we do that kind of search on a document, the question "how much?" is out of context so what we get out of an embedding will not be useful.

One workaround is using the sum of all the previous messages from the users input. Maybe the user asked a question and received a response, so maybe we take all the messages to generate an embedding, but the problem is maybe the user is talking about one topic and then a completely different topic in the most recent message, so we might end up with an embedding that trends towards the first couple of questions, but it will not answer the most recent question.

![](https://private-user-images.githubusercontent.com/13081018/359940111-9f24af27-99f4-4137-bbe2-a79800ab9277.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjQyNDk5MDEsIm5iZiI6MTcyNDI0OTYwMSwicGF0aCI6Ii8xMzA4MTAxOC8zNTk5NDAxMTEtOWYyNGFmMjctOTlmNC00MTM3LWJiZTItYTc5ODAwYWI5Mjc3LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MjElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODIxVDE0MTMyMVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWFmNzgzOTdhMDQ0MmVjNmVhY2QyNjRiYjYxOGQ3MmUwNjExMjY5MzM1MGE2ODc5YWFiMWViODBhNWZhZTA1ZGMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.P-oBuIuJ7kub7d8jtjdz3rV3BC7Goe2uWzT_2W0kRZU)

We can already see we are going to get some weird output from this because the context we are providing has nothing to do with how spice is made. So making use of a standard **RetrievalQA** chain is not going to yield very good results so we probably do not want to do it. So instead lets take a look at option number 2, slightly different in nature called a **ConversationalRetrieval Chain**.

![](https://private-user-images.githubusercontent.com/13081018/359942980-1f9b5135-af99-4c53-b3d5-57116ec709e8.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjQyNTAxNzMsIm5iZiI6MTcyNDI0OTg3MywicGF0aCI6Ii8xMzA4MTAxOC8zNTk5NDI5ODAtMWY5YjUxMzUtYWY5OS00YzUzLWIzZDUtNTcxMTZlYzcwOWU4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MjElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODIxVDE0MTc1M1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTAxMTRmYTViMzQxMmRjZTEzZDQ4YjFhNDhmOWIzMzdjYTM1YjFmMWI2ODIzYWFjNjcwMWIyMGRjMjFlNzgwMDcmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.4xPmPWt1L4U4N44AoBb8FV__rJmtlYretmukeHdM_Vk)

The word **Conversational** in there indicates this would probably suit us better. A **ConversationalRetrieval Chain** is a bit tricky, it actually consists of two chains inside of it. In the source code its referred to as the **Condense Question Chain** and the **Combine Docs Chain**. Both of these chains are support by a single copy of **memory**.

#### How ConversationalRetrieval Chain Works
When we first feed a message into the **ConversationalRetrieval Chain** for the first time, our **memory** starts out as completely empty.
![](https://private-user-images.githubusercontent.com/13081018/359947141-16545a16-888d-4fab-a112-3f73e1240d57.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjQyNTA0MjcsIm5iZiI6MTcyNDI1MDEyNywicGF0aCI6Ii8xMzA4MTAxOC8zNTk5NDcxNDEtMTY1NDVhMTYtODg4ZC00ZmFiLWExMTItM2Y3M2UxMjQwZDU3LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MjElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODIxVDE0MjIwN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTJkMGM0ZGZkM2Q5ZmY2MTQxYzVjNmQyODc3YmJhZWY5YzY2MmQ3MGNkNTJjOTEzMmFlMzBjYTQ2ZjU4ZmQ0ZDAmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.5_t_mBs_fFXq54BrjehZy55B0Gk-c4Q1eTCTinVtc08)

The **Combine Docs Chain** works identical to how a **RetrievalQA Chain** works. So we take the users question, generate embedding, do the look up, find the document, put it into a prompt, feed it into the model, get a response.

Once there is something in memory the **Condense Question Chain** will not be skipped. S

So what happens if we were to send a second message into this chain?
![](https://private-user-images.githubusercontent.com/13081018/361145499-b764c685-5e32-4d55-930c-ebcaeab406d7.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjQ1MDc4MTIsIm5iZiI6MTcyNDUwNzUxMiwicGF0aCI6Ii8xMzA4MTAxOC8zNjExNDU0OTktYjc2NGM2ODUtNWUzMi00ZDU1LTkzMGMtZWJjYWVhYjQwNmQ3LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MjQlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODI0VDEzNTE1MlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWE0NTZmZTQ2NzQ4NTVlOWNlMDNmMjIyZDRlYjQzOTQ4MmQzZmRhMzAzZTA0YThmMGEwODRjN2FjMTFiNjBmNDAmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.sfamwi2lLT--6PcvFSyk3FJgqmZPxVMiNjzE-qzPJKk)

Because there is something inside of memory, the **Condense Question Chain** runs and takes the users new input, plus all the original messages exchanged in memory and merge it into a prompt and the prompt in the example, is directly out of the source code of LangChain. It says we will take all previous messages, put them in here and put in the users latest question and ask the LLM to rephrase the users question to be its own standalone single refined question.

We take the original human message, the follow up message, the new user message and that gets sent off to the LLM.

So in this case we might get back a response of "exactly how much spice does India produce?". 

This refined question is passed along to the **Combined Docs Chain**, a similarity search is done, get some result, the question plus relevant document gets merged into the prompt, fed to the LLM and get a response, so this way we get something that makes sense and within context.

In this app I put together this idea of custom memory and merge it into the **Conversational Retrieval Chain** and ensure the retriever scopes any retrieval it makes.

