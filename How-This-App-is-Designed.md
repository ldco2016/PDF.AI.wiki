I have labeled some of the different files and folders inside this app in order to help explain how it is designed.

![](https://private-user-images.githubusercontent.com/13081018/351411723-b988dd38-8816-44b9-89db-05e63bd52aa1.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE3NTI1NTYsIm5iZiI6MTcyMTc1MjI1NiwicGF0aCI6Ii8xMzA4MTAxOC8zNTE0MTE3MjMtYjk4OGRkMzgtODgxNi00NGI5LTg5ZGItMDVlNjNiZDUyYWExLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzIzVDE2MzA1NlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWM5ZjFhOTlhMzg3NjQ1ZTJiODFiMDA4YmVmNWY0MGU2ODc4ZTYxYjBkNThhYzlmOWQ1NTQwMjI0NDZiMmI0ZTQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.N1wpOpBe2ycJsz-Ya7KuKyqPNvUui934EAQX_qaUYZo)

The two we will focus on is inside the app folder, which is `chat/` and `web/`. We will add a ton of code to the `chat/` for text generation and all this LangChain related stuff. We will define a ton of environment variables inside the `.env` file, but for the purposes of app security you will not have access to that file in this repository.

The goal of this application is the **app.chat** module. I will be adding a ton of code to it and then there is the **app.web** which is about web development.

I have designed these modules to interact with each other at specific functions:
![](https://private-user-images.githubusercontent.com/13081018/351412986-61d63042-785d-45d3-ad6e-6fe776d20a82.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE3NTI4MTAsIm5iZiI6MTcyMTc1MjUxMCwicGF0aCI6Ii8xMzA4MTAxOC8zNTE0MTI5ODYtNjFkNjMwNDItNzg1ZC00NWQzLWFkNmUtNmZlNzc2ZDIwYTgyLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzIzVDE2MzUxMFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTE2Yjk5NTdlODIzMGU5ODNjMWUzNjQxMzAxMmQ2YTFlNTI1MTJkNGM4ZTcxOGNjYTZlYThkZDg0M2Y1MzdkMWMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.To2qLA-q19fOOHVd4fjoAeVrJV5I_asm4s_TT9A2ij8)

We call four different functions provided by the web module. These functions have been implemented inside the **app.web** in __api.py__:

```python
from typing import Dict
from langchain.schema.messages import AIMessage, HumanMessage, SystemMessage
from app.web.db import db
from app.web.db.models import Message
from app.web.db.models.conversation import Conversation


def get_messages_by_conversation_id(
    conversation_id: str,
) -> AIMessage | HumanMessage | SystemMessage:
    """
    Finds all messages that belong to the given conversation_id

    :param conversation_id: The id of the conversation

    :return: A list of messages
    """
    messages = (
        db.session.query(Message)
        .filter_by(conversation_id=conversation_id)
        .order_by(Message.created_on.desc())
    )
    return [message.as_lc_message() for message in messages]


def add_message_to_conversation(
    conversation_id: str, role: str, content: str
) -> Message:
    """
    Creates and stores a new message tied to the given conversation_id
        with the provided role and content

    :param conversation_id: The id of the conversation
    :param role: The role of the message
    :param content: The content of the message

    :return: The created message
    """
    return Message.create(
        conversation_id=conversation_id,
        role=role,
        content=content,
    )


def get_conversation_components(conversation_id: str) -> Dict[str, str]:
    """
    Returns the components used in a conversation
    """
    conversation = Conversation.find_by(id=conversation_id)
    return {
        "llm": conversation.llm,
        "retriever": conversation.retriever,
        "memory": conversation.memory,
    }


def set_conversation_components(
    conversation_id: str, llm: str, retriever: str, memory: str
) -> None:
    """
    Sets the components used by a conversation
    """
    conversation = Conversation.find_by(id=conversation_id)
    conversation.update(llm=llm, retriever=retriever, memory=memory)
```

At some point in time the web module will need to call functions that the app chat module has implemented:

![](https://private-user-images.githubusercontent.com/13081018/351414637-33b4b13d-fee9-4314-a958-37a98540cd37.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE3NTMxMzIsIm5iZiI6MTcyMTc1MjgzMiwicGF0aCI6Ii8xMzA4MTAxOC8zNTE0MTQ2MzctMzNiNGIxM2QtZmVlOS00MzE0LWE5NTgtMzdhOTg1NDBjZDM3LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzIzVDE2NDAzMlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWNhYmIyZGVkOTk3ODAwODdiMWZkMzdlMGI4ZTBmZDg5YTNlNTlmNTJiMjdmNWQxMDIxNWE5NDJjZTUxYzU5NTUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.YFeXhTnZymyGGP4B1Lj9QCvGPXK87pjcvYs4jgM9RSg)

I wanted to make it super obvious how these modules interact with each other. The **app.chat** is a standalone module that can be used somewhere else, making this code very reusable and interesting.

As of this writing I am working on implementing the four functions of the **app.chat** module: `build_chat()`, `create_embeddings_for_pdf()`, `score_conversation()` and `get_scores()`.


