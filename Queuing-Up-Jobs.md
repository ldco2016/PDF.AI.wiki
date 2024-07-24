Whenever someone uploads a pdf file instead of uploading all the embeddings immediately, we are going to receive the file and queue up a job and send it to the worker and tell the worker to generate all those embeddings.

![](https://private-user-images.githubusercontent.com/13081018/351843746-cfc80131-b928-448b-81ec-48b05c280798.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE4NDg4MzgsIm5iZiI6MTcyMTg0ODUzOCwicGF0aCI6Ii8xMzA4MTAxOC8zNTE4NDM3NDYtY2ZjODAxMzEtYjkyOC00NDhiLTgxZWMtNDhiMDVjMjgwNzk4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjQlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzI0VDE5MTUzOFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWUwOGYxNDAyYjI3NGRmNzA2OGJkMGZjNDgyNTU5OTI5MDVmMDE5MDU4MGIxYTliNjQwNGUzZWU4ZjcyZjBlYjImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.ieqgbfOFwHf7WikemYV8KOIZQwbOaX7IDuFn3bUdnJs)

Inside of `app/web/views/pdf_views.py`: 

```python
@bp.route("/", methods=["POST"])
@login_required
@handle_file_upload
def upload_file(file_id, file_path, file_name):
    res, status_code = files.upload(file_path)
    if status_code >= 400:
        return res, status_code

    pdf = Pdf.create(id=file_id, name=file_name, user_id=g.user.id)

    # TODO: Defer this to be processed by the worker
    process_document(pdf.id)

    return pdf.as_dict()
```
This is the function responsible for uploading a file into our project. You can read the code and get an idea of what is going on. First we receive the upload:

```python
res, status_code = files.upload(file_path)
    if status_code >= 400:
        return res, status_code
```

Then we create a record inside the database to say, "hey, here is a file that was created by some particular user":

```python
pdf = Pdf.create(id=file_id, name=file_name, user_id=g.user.id)
```

And then after that a function is called named:

```python
# TODO: Defer this to be processed by the worker
    process_document(pdf.id)
```

And you will notice there is a todo on there. This is the function that kicks off the entire process of going through the pdf, downloading the embeddings and so on. We find the implementation of this function by doing a command/control + click on it:

```python
from celery import shared_task

from app.web.db.models import Pdf
from app.web.files import download
from app.chat import create_embeddings_for_pdf


@shared_task()
def process_document(pdf_id: int):
    pdf = Pdf.find_by(id=pdf_id)
    with download(pdf.id) as pdf_path:
        create_embeddings_for_pdf(pdf.id, pdf_path)
```

Now, what is the point of all this? To help us understand how to define a job, which with Celery its incredibly simple and straightfoward. Er import a decorator called `@shared_task()`, but instead of immediately calling the function, Celery creates this job and sends it to the worker to be processed and run over there.

To call this job, back inside of `pdf_views.py`, rather than calling the function normally, we make a small change like so:

```python
# TODO: Defer this to be processed by the worker
    process_document.delay(pdf.id)
```

That's it! Thats whats going to ensure that instead of immediately calling that function right away it sends the job over to the worker and process it over there and so now I can remove the comment as well:

```python
@bp.route("/", methods=["POST"])
@login_required
@handle_file_upload
def upload_file(file_id, file_path, file_name):
    res, status_code = files.upload(file_path)
    if status_code >= 400:
        return res, status_code

    pdf = Pdf.create(id=file_id, name=file_name, user_id=g.user.id)

    process_document.delay(pdf.id)

    return pdf.as_dict()
```

So after starting up the python server with `inv dev`, the `redis-server` and `inv devworker` for the worker, then I attempt to upload the document again and you see a brief delay in the progress bar, but you do see the progress bar complete and then if you look in the terminal for the worker you see the following:

```
[tasks]
  . app.web.tasks.embeddings.process_document

[2024-07-24 14:54:01,083: INFO/MainProcess] Connected to redis://localhost:6379//
[2024-07-24 14:54:01,088: INFO/MainProcess] mingle: searching for neighbors
[2024-07-24 14:54:02,096: INFO/MainProcess] mingle: all alone
[2024-07-24 14:54:02,109: INFO/MainProcess] celery@Luiss-MacBook-Pro.local ready.
[2024-07-24 14:57:08,542: INFO/MainProcess] Task app.web.tasks.embeddings.process_document[a9a19526-f4e3-4a25-9b3f-d834a353d6a7] received
[2024-07-24 14:57:12,810: INFO/MainProcess] Task app.web.tasks.embeddings.process_document[a9a19526-f4e3-4a25-9b3f-d834a353d6a7] succeeded in 4.262800140015315s: None
```

Take not of the two lines:

```
[2024-07-24 14:57:08,542: INFO/MainProcess] Task app.web.tasks.embeddings.process_document[a9a19526-f4e3-4a25-9b3f-d834a353d6a7] received
[2024-07-24 14:57:12,810: INFO/MainProcess] Task app.web.tasks.embeddings.process_document[a9a19526-f4e3-4a25-9b3f-d834a353d6a7] succeeded in 
```
This is the process of inserting those vectors into our pinecone index and then we are told that the task has succeeded. That's it! We have added successfully a worker process to our project and we've delegated generating those embeddings to the worker. So no longer does a user have to sit around and wait for the embeddings to be created. They can sit back and then return and ask some questions once the embeddings have been created.
