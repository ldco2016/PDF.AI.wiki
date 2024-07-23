We will need to import two libraries:

```python
from langchain.document_loaders import PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
```

Now we can work on the function itself:

```python
from langchain.document_loaders import PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter

def create_embeddings_for_pdf(pdf_id: str, pdf_path: str):
    text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=100)

    pass
```

After creating the splitter we can then load up the pdf itself by creating a loader and passing in the path to the pdf file on the hard drive like so:

```python
from langchain.document_loaders import PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter

def create_embeddings_for_pdf(pdf_id: str, pdf_path: str):
    text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=100)

    loader = PyPDFLoader(pdf_path)
    docs = loader.load_and_split(text_splitter)

    pass
```

And now I will print docs:

```python
from langchain.document_loaders import PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter

def create_embeddings_for_pdf(pdf_id: str, pdf_path: str):
    text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=100)

    loader = PyPDFLoader(pdf_path)
    docs = loader.load_and_split(text_splitter)

    print(docs)

    pass
```
I will save the file and ensure I am running my program in my terminal. Next we will upload a pdf and ensure we can correctly extract text from the pdf.