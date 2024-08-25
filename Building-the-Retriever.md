![](https://private-user-images.githubusercontent.com/13081018/361177559-0e141061-b9ba-4c94-a2ed-ff9753d64747.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjQ1NDUxMTQsIm5iZiI6MTcyNDU0NDgxNCwicGF0aCI6Ii8xMzA4MTAxOC8zNjExNzc1NTktMGUxNDEwNjEtYjliYS00Yzk0LWEyZWQtZmY5NzUzZDY0NzQ3LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MjUlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODI1VDAwMTMzNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWY4NDVlMTc3Zjg0NTExZTk2MjJlM2FmMTYwZTZhOTIzNzFmMjNiOWU0N2U1MjlhNjExYzMxOWNkOTJiNTk3ZDMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.mYRFAs5oGJOhgshWB54czvKcqMozkAkWiE5V_aMc1sY)

The tricky part about a retriever is that we need to scope it so it only tries to find documents related to the PDF that the user is asking about. Eventually we may have many different people making use of the application at the same time. 

![](https://private-user-images.githubusercontent.com/13081018/361177618-14d16f56-0b5f-4128-855d-0c2240f48e31.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjQ1NDUyODksIm5iZiI6MTcyNDU0NDk4OSwicGF0aCI6Ii8xMzA4MTAxOC8zNjExNzc2MTgtMTRkMTZmNTYtMGI1Zi00MTI4LTg1NWQtMGMyMjQwZjQ4ZTMxLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MjUlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODI1VDAwMTYyOVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTNlN2IxNTcyNTcwMzJjY2I1MTkyMTljODhiN2JkNmU3MzliZGNlZmEyMTUwZjczYzIyNzk3NTViMWZlNDRjZTcmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.QOFdqqQk7sxP5vODU9aed_CmrlF-kCpG-9J9JzAI4rA)

If these two users made a request at the exact same time, we would need two different retrievers, one for **User A** that has been scoped to only look for documents that have an id of 123, and another one for **User B** who has been scoped to only look for documents that have an id of 456. To figure out what for what id pdf the user is trying to chat with, there is one other piece of information, whenever a user makes a request, its going to initially be handled by **app.web** inside my **Python Server**. **app.web** is going to use some functions as defined in our **app.chat** module, in particular when building a user question its going to call the `build_chat()`. To help `build_chat()` understand some context about the question that is coming into the chat, **app.web** is going to pass along an argument referred to as **ChatArgs**, this is an object that tells us a lot of important information about who exactly we are trying to retrieve some text for. Lets see how **ChatArgs** fits into everything.

Let's go to `app/chat/`chat.py`:

```python
from app.chat.models import ChatArgs


def build_chat(chat_args: ChatArgs):
    """
    :param chat_args: ChatArgs object containing
        conversation_id, pdf_id, metadata, and streaming flag.

    :return: A chain

    Example Usage:

        chain = build_chat(chat_args)
    """

    pass
```
In `build_chat()` function we have an argument of `chat_args` with type of `ChatArgs`. The definition of the `ChatArgs` object or what structure it has, you can find inside the `chat/models/__init__.py` file:
```python
class ChatArgs(BaseModel, extra=Extra.allow):
    conversation_id: str
    pdf_id: str
    metadata: Metadata
    streaming: bool
```
It is an object that will have a `conversation_id`, a `pdf_id`, some `metadata` and a boolean flag of whether or not we should stream back a response (more on streaming later). We are going to receive the `ChatArgs` object into the `build_chat()` function quite a bit to customize this chain we are putting together. So as we build up these retrievers, we are going to define a function, its going to build a retriever for us and receive as an argument that `chat_args` argument.

It all sounds confusing, but lets look at some code. In my `chat/vector_stores/pinecone.py`, I will make a function called `build_retriever()` like so, `def build_retriever()`. I will assume that it will be called with the entire `chat_args` object like so: `def build_retriever(chat_args):`

If I want to refer to the incoming pdf id of the incoming text generation request, we would do the following:
```python
def build_retriever(chat_args):
  chat_args.pdf_id
```
Thats how we figure out the current `pdf_id` and now we will build up our retriever like so:
```python
def build_retriever(chat_args):
  search_kwargs = {""}
```
We enter our similarity look up like so:
```python
def build_retriever(chat_args):
  search_kwargs = {"filter": {"pdf_id": chat_args.pdf_id}}
```
I will then return `vector_store` as a retriever and apply that search keyword argument like so:
```python
def build_retriever(chat_args):
  search_kwargs = {"filter": {"pdf_id": chat_args.pdf_id}}
  return vector_store.as_retriever(
    search_kwargs=search_kwargs
  )
```
So now we are going to get back a retriever that has been nicely scoped. Now, how do we use this? Let's go back to `app/chat/chat.py`:
```python
from app.chat.models import ChatArgs
from app.chat.vector_stores.pinecone import build_retriever


def build_chat(chat_args: ChatArgs):
    retriever = build_retriever(chat_args)
```
We now have a `retriever` and its nicely scoped, we can use it to build up any chain we want.