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
