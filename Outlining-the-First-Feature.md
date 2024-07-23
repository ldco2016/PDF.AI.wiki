```python
def create_embeddings_for_pdf(pdf_id: str, pdf_path: str):
    """
    Generate and store embeddings for the given pdf

    1. Extract text from the specified PDF.
    2. Divide the extracted text into manageable chunks.
    3. Generate an embedding for each chunk.
    4. Persist the generated embeddings.

    :param pdf_id: The unique identifier for the PDF.
    :param pdf_path: The file path to the PDF.

    Example Usage:

    create_embeddings_for_pdf('123456', '/path/to/pdf')
    """

    pass
```

All we have to do is implement this function correctly, a large part of this app will work as expected.

Here is the general idea:
![](https://private-user-images.githubusercontent.com/13081018/351417109-2fd81084-b373-4f7c-b1c0-062b56cfffd8.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE3NTM1MzQsIm5iZiI6MTcyMTc1MzIzNCwicGF0aCI6Ii8xMzA4MTAxOC8zNTE0MTcxMDktMmZkODEwODQtYjM3My00ZjdjLWIxYzAtMDYyYjU2Y2ZmZmQ4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzIzVDE2NDcxNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTVjNzliMjcyNTU2MTQwM2JmOTcwOWUwYjk3MDM5MjlmMDAyNTRmOTEzNjUxNWIxNDQ2MmVhZThkMGU3Y2YyZGYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.TLL-AAiToaei01ncEwS-lw9b5eslH63lqjMiwL3Znww)

Everything is going to begin inside the app with a user uploading a pdf to the server. 

This is a simplified upload flow.

When the pdf is uploaded it gets saved to some directory on the server's hard drive at the same time, the pdf is also given a randomly generated identifier. The server will realize it needs to split the pdf into different chunks, create embeddings and store them inside a vector store. To do so the server will call **create_embeddings_for_pdf()**.

To call that function the web module code will provide two arguments to this function, the `pdf_id` and `pdf_path`. The `pdf_id` is the randomly generated unique identifier. The `pdf_path` is the location on the servers hard drive of where that pdf exists.

Those two arguments go into the **create_embeddings_for_pdf()** function.

LangChain has a ton of loaders to work with lots of different files. I have experience using a loader to load text from text documents and to load and extract text from a pdf as well. I also show I have experience working with a **TextSplitter**.

Text chunks are better known as __documents__.

After adding the documents to a **vector store**, we create embeddings for each separate document. I have previous experience using a vector store called Chroma. In this case we are going to use a vector store database called Pinecone. I have experience with more than one vector store because so many companies are creating vector stores everyday that nobody really knows which vector store we are going to be using five years from now so its a good time to get experience with all of them or as many as you can.

This first function is straightforward.
