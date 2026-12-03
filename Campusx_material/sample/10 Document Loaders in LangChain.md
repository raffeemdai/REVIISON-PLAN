---
title: "Document Loaders in LangChain: Load Text, PDFs, Web Pages, and CSVs — Part 10"
author: Shubham Nagar
author_url: "https://medium.com/@shubhamnagar234"
published: 2026-09-25
source: Medium
source_url: "https://medium.com/@shubhamnagar234/document-loaders-in-langchain-load-text-pdfs-web-pages-and-csvs-part-10-dbeef0e9f26b"
reading_time: 25 min read
---

# Document Loaders in LangChain: Load Text, PDFs, Web Pages, and CSVs — Part 10

> A beginner-friendly guide to loading data from different sources into LangChain `Document` objects.

In the previous parts, we learned how LangChain components can be connected together using **Runnables** and **LCEL**.

But there is one important question:

> **Where does the information used by our AI application actually come from?**
>
> An LLM can generate impressive responses, but many real-world applications need to work with information that exists outside the model itself — such as **text files, PDFs, websites, and CSV files**.
>
> Before this information can be processed, embedded, retrieved, or passed to an LLM, we first need to **load it into our application**.
>
> This is where **Document Loaders** come in.

LangChain provides different document loaders for different data sources. These loaders convert external data into a common format, usually a LangChain `Document` object, making the data easier to use in downstream pipelines.

In this part, we will understand how these loaders work and build small examples using them.

## Overview

- _What is Retrieval-Augmented Generation (RAG)?_
- _What are Document Loaders?_
- _Types of Document Loaders_
- **_TextLoader_**
- **_PyPDFLoader_**
- **_DirectoryLoader_**
- **_load()_**_vs_**_lazy_load()_**
- **_WebBaseLoader_**
- **_CSVLoader_**
- _Key Takeaways_
- _Conclusion_
- _What’s Next?_

## What is Retrieval-Augmented Generation (RAG)?

Before diving into Document Loaders, it is useful to understand where they fit into a larger AI application.

**Retrieval-Augmented Generation (RAG)** combines information retrieval with language generation. The system retrieves relevant documents from a knowledge base and provides them as context to the language model so it can generate more accurate and grounded responses.

A typical RAG system involves several components:

![Diagram showing RAG connected with Document Loaders, Text Splitters, Vector Databases, and Retrievers.](https://miro.medium.com/v2/1*adm_9DhGCWM7Iq3PSgZwxQ.png)

_\_The major components involved in a Retrieval-Augmented Generation (RAG) system.\__

One of the first steps in this process is getting information **from its original source into LangChain**.

That is exactly the problem Document Loaders solve.

> **Document Loaders are the entry point for bringing external information into a LangChain application.**

## What are Document Loaders?

In a real-world AI application, information can come from many different sources — **text files, PDFs, websites, CSV files, and more**.

The problem is that each source has a different format.

LangChain solves this using **Document Loaders**.

Document Loaders are components in LangChain that load data from different sources and convert it into a **standardized format**, usually a LangChain `Document` object. This makes the loaded data easier to use for **chunking, embedding, retrieval, and generation**.

A LangChain `Document` generally contains two important pieces of information:

```
Document(
    page_content="The actual text content",
    metadata={"source": "filename.pdf", ...}
)
```

Here:

- **page_content** contains the actual text extracted from the source.
- **metadata** contains additional information about the document, such as its source or other relevant details.

### Why Do We Need Document Loaders?

Imagine we have information stored in different sources:

```
Text File ──────┐
PDF File ───────┤
Website ────────┼──→ Document Loader → Document Objects
CSV File ───────┘
```

Each source can use a different loader, but the output can be represented using the common `Document` format.

This allows the rest of our LangChain pipeline to work with the loaded information without needing to handle every source format separately.

For example:

- A .txt file can be loaded using **TextLoader**.
- A PDF can be loaded using **PyPDFLoader**.
- Multiple files in a folder can be loaded using **DirectoryLoader**.
- A web page can be loaded using **WebBaseLoader**.
- A CSV file can be loaded using **CSVLoader**.

We’ll explore each of these loaders throughout this part.

### Where Do Document Loaders Fit in RAG?

Document Loaders are one of the first steps in a typical RAG pipeline.

```
Data Source
    ↓
Document Loader
    ↓
Document Objects
    ↓
Text Splitting
    ↓
Embeddings
    ↓
Vector Database
    ↓
Retrieval
    ↓
LLM
```

The loader’s job is primarily to **bring the external data into LangChain**. The later stages can then process and retrieve that information when building a RAG application.

> **Document Loaders convert data from different sources into a standardized**`Document`**format so it can be processed and used throughout a LangChain pipeline.**

Next, let’s look at the **different types of Document Loaders** available in LangChain.

## Types of Document Loaders

LangChain provides different **Document Loaders** depending on where our data comes from.

The main idea is simple:

```
Different Data Sources
        ↓
Document Loaders
        ↓
LangChain Document Objects
```

This gives us a consistent way to work with information from different sources.

![Different types of Document Loaders available in LangChain for loading data from various sources.](https://miro.medium.com/v2/1*8gxZXJvULGXnOTbcmvlVZQ.png)

_Different types of Document Loaders available in LangChain for loading data from various sources._

Some commonly used Document Loaders are:

- **TextLoader** — loads content from text files.
- **PyPDFLoader** — loads content from PDF files.
- **WebBaseLoader** — loads and extracts content from web pages.
- **CSVLoader** — loads data from CSV files.

There are also loaders such as `DirectoryLoader`, which can load multiple files from a directory.

The important part is that, regardless of the original source, the loader gives us LangChain `Document` objects that can then be processed further.

![Document Loaders Flow](https://miro.medium.com/v2/1*ktyNvwh29Lt8kbG_gAQzkg.png)

_Document Loaders Flow_

### How Different Loaders Fit Together

For example, suppose we have information stored in different formats:

```
TXT File ──────→ TextLoader ────────┐
PDF File ──────→ PyPDFLoader ───────┤
Website ───────→ WebBaseLoader ─────┼──→ Document
CSV File ──────→ CSVLoader ─────────┤
Directory ─────→ DirectoryLoader ───┘
```

Once the data has been loaded, the next steps can remain largely the same.

We can then **split the documents, create embeddings, store them in a vector database, retrieve relevant information, and provide it to an LLM**.

This common document format is what makes Document Loaders useful as the starting point for many LangChain workflows.

> **Different Document Loaders handle different data sources, but they bring that information into LangChain in a common**`Document`**format.**

In the next sections, we’ll look at these loaders one by one, starting with the simplest one: `TextLoader`.

## TextLoader

`TextLoader` is one of the simplest and most commonly used Document Loaders in LangChain. It reads a plain text (`.txt`) file and converts its contents into LangChain `Document` objects.

This makes it useful when we want to bring plain text data into a LangChain pipeline for further processing.

### Use Cases

`TextLoader` is useful for loading:

- Chat logs
- Scraped text
- Transcripts
- Code snippets
- Other plain-text data

For example, if we have a file named `cricket.txt`, `TextLoader` can read the file and return its content as a `Document`. The loaded document contains the actual text in `page_content` along with information about the source in `metadata`.

### Limitation

The main limitation is that `TextLoader` is intended for **plain text files**. For formats such as PDFs, web pages, or CSV files, we use specialized loaders such as `PyPDFLoader`, `WebBaseLoader`, or `CSVLoader`.

### Flow

The basic flow looks like this:

```
Text File
   ↓
TextLoader
   ↓
Document
   ↓
page_content + metadata
```

![Flow showing a text file being loaded by TextLoader and converted into a LangChain Document with page content and metadata.](https://miro.medium.com/v2/1*FrP8AQYYVhIZZhe_RndWbQ.png)

_\_TextLoader reads a text file and converts it into a LangChain\_`Document`\_containing the file content and metadata.\__

### Example: Loading a Text File

Let’s see how we can load a text file using `TextLoader`.

```python
# If using ChatOpenAI
# from langchain_openai import ChatOpenAI

# If using ChatGoogleGenerativeAI
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_community.document_loaders import TextLoader
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import PromptTemplate
from dotenv import load_dotenv

load_dotenv()

# If using ChatOpenAI
# Initialize ChatOpenAI
# llm = ChatOpenAI(model="gpt-4o-mini")

# If using ChatGoogleGenerativeAI
# Initialize ChatGoogleGenerativeAI
llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")

# Prompt
prompt = PromptTemplate(
    template="Write a summary for the following poem:\n{poem}",
    input_variables=["poem"]
)

parser = StrOutputParser()

# Load Text File
loader = TextLoader("cricket.txt", encoding="utf-8")

docs = loader.load()

print(type(docs))
print(len(docs))

print("\nPage Content:\n")
print(docs[0].page_content)

print("\nMetadata:\n")
print(docs[0].metadata)

# LCEL Chain
chain = prompt | llm | parser

result = chain.invoke({"poem": docs[0].page_content})

print("\nSummary:\n")
print(result)
```

This example follows the project implementation: the `cricket.txt` file is loaded using `TextLoader`, and the resulting document is then passed into a simple LCEL chain containing a prompt, Gemini model, and `StrOutputParser`.

### Understanding the Code

The first important step is creating the loader:

```
loader = TextLoader("cricket.txt", encoding="utf-8")
```

Here, `TextLoader` is given the path to the text file. The `encoding="utf-8"` parameter ensures that the text file is read using UTF-8 encoding.

We then load the file:

```
docs = loader.load()
```

The `load()` method reads the file and returns the loaded content as a list of LangChain `Document` objects.

We can access the actual text using:

```
docs[0].page_content
```

And we can inspect information about the source file using:

```
docs[0].metadata
```

The project then passes the extracted text into the LCEL pipeline:

```
chain = prompt | model | parser
```

Finally, the chain is invoked with the text from the first document:

```
result = chain.invoke({"poem": docs[0].page_content})
```

This sends the loaded text through the prompt, LLM, and output parser.

### Output

When we run the program, `TextLoader` first loads `cricket.txt` and returns the content as a list of LangChain `Document` objects.

The program then prints the type of the returned object, the number of documents, the content of the first document, its metadata, and finally the summary generated by the LLM.

The output will look similar to this:

```
<class 'list'>
1

Page Content:

[Content loaded from cricket.txt]

Metadata:

{'source': 'cricket.txt'}

Summary:

[LLM-generated summary of the poem]
```

The exact summary will depend on the content of `cricket.txt` and the model being used, so the generated text may vary.

The important parts of the output are:

- list → load() returns a list of Document objects.
- 1 → this text file produces one Document.
- Page Content → the actual text loaded from cricket.txt.
- Metadata → information about the source of the document.
- Summary → the final response generated by the LLM.

### How the Code Executes

Now let’s look at the complete execution flow from the input file to the final response.

The execution follows this flow:

```
cricket.txt
    ↓
TextLoader
    ↓
loader.load()
    ↓
List of Document objects
    ↓
docs[0].page_content
    ↓
PromptTemplate
    ↓
LLM
    ↓
StrOutputParser
    ↓
Generated Summary
```

Let’s break this execution down step by step:

1. Load the text file

`TextLoader` reads `cricket.txt` and creates a `Document` containing the file's text and metadata.

**2. Access the document content**

The program uses `docs[0].page_content` to extract the actual text from the first `Document`.

**3. Build the prompt**

The extracted text is provided to the `{poem}` variable in the `PromptTemplate`.

**4. Send the prompt to the LLM**

The formatted prompt is passed to the selected language model through the LCEL pipeline.

**5. Parse the response**

`StrOutputParser` converts the model's response into a plain string.

**6. Print the result**

The final string is stored in `result` and printed as the generated summary.

So, the complete process is:

```
Text File
   ↓
Load as Document
   ↓
Extract Content
   ↓
Create Prompt
   ↓
Generate Response
   ↓
Parse Response
   ↓
Print Summary
```

> `TextLoader`**provides a simple way to bring plain-text files into LangChain as**`Document`**objects, which can then be processed by the rest of our AI pipeline.**

Next, we’ll look at `PyPDFLoader` and see how LangChain handles PDF documents.

## PyPDFLoader

`PyPDFLoader` is a Document Loader in LangChain used to load content from PDF files. It reads the PDF and converts its pages into LangChain `Document` objects.

Unlike `TextLoader`, which generally creates a single document from a text file, `PyPDFLoader` processes a PDF **page by page**, allowing each page to be represented as a separate `Document`.

For example, a PDF with three pages can produce three `Document` objects, with each document containing the text and metadata associated with that page.

### Example Document Structure

A loaded PDF can be represented conceptually like this:

```
[
    Document(
        page_content="Text from page 1",
        metadata={"page": 0, "source": "filename.pdf", ...}
    ),
    Document(
        page_content="Text from page 2",
        metadata={"page": 1, "source": "filename.pdf", ...}
    ),
    ...
]
```

This page-level structure is particularly useful when we later want to process, search, split, or retrieve specific parts of a PDF.

### Limitations

`PyPDFLoader` uses the **PyPDF** library under the hood, so it may not work well with:

- Scanned PDFs where the content is stored as images
- Complex PDF layouts
- PDFs where extracting structured elements such as tables requires more specialized handling

For these cases, other PDF loaders may be more suitable:

- Simple, clean PDFs → PyPDFLoader
- PDFs with tables or columns → PDFPlumberLoader
- Scanned/image PDFs → UnstructuredPDFLoader or AmazonTextractPDFLoader
- PDFs where layout and image data are important → PyMuPDFLoader
- Best structure extraction → UnstructuredPDFLoader

### Flow

The basic flow looks like this:

```
PDF File
   ↓
PyPDFLoader
   ↓
List[Document]
   ↓
Document 1 → Page 1
Document 2 → Page 2
Document 3 → Page 3
   ↓
page_content + metadata
```

![Flow showing a PDF file being processed by PyPDFLoader and converted into multiple Document objects representing individual PDF pages.](https://miro.medium.com/v2/1*8xC9UGTi5HvzJE0IujaiDQ.png)

_\_PyPDFLoader loads a PDF and converts each page into a separate LangChain\_`Document`\_with its content and metadata.\__

### Example: Loading a PDF

Let’s use `PyPDFLoader` to load a PDF and then summarize the content of its first page.

Following the same approach as our previous `TextLoader` example, we can support either **ChatOpenAI** or **ChatGoogleGenerativeAI** by changing only the import and model initialization.

```python
# If using ChatOpenAI
# from langchain_openai import ChatOpenAI
# If using ChatGoogleGenerativeAI
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_community.document_loaders import PyPDFLoader
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from dotenv import load_dotenv
load_dotenv()
# If using ChatOpenAI
# Initialize ChatOpenAI
# llm = ChatOpenAI(model="gpt-4o-mini")
# If using ChatGoogleGenerativeAI
# Initialize ChatGoogleGenerativeAI
llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")
# Load PDF
loader = PyPDFLoader("ML-Course-Syllabus.pdf")
docs = loader.load()
print(type(docs))
print(len(docs))
print("\nPage Content:\n")
print(docs[0].page_content)
print("\nMetadata:\n")
print(docs[0].metadata)
# Prompt
prompt = PromptTemplate(
    template="Write a summary of the following text:\n\n{text}",
    input_variables=["text"]
)
parser = StrOutputParser()
# LCEL Chain
chain = prompt | llm | parser
# Summarize first page
result = chain.invoke({
    "text": docs[0].page_content
})
print("\nSummary:\n")
print(result)
```

The project implementation follows this same flow: `PyPDFLoader` loads `ML-Course-Syllabus.pdf`, the resulting `Document` objects are inspected, and the first page's `page_content` is passed into a prompt → model → parser LCEL chain.

### Understanding the Code

First, we create the loader:

```
loader = PyPDFLoader("ML-Course-Syllabus.pdf")
```

Then we load the PDF:

```
docs = loader.load()
```

The result is a list of `Document` objects, with each PDF page represented separately.

We can access the content of the first page using:

```
docs[0].page_content
```

And inspect its metadata using:

```
docs[0].metadata
```

Finally, we pass the first page’s content into our LCEL pipeline:

```
chain = prompt | llm | parser

result = chain.invoke({
    "text": docs[0].page_content
})
```

### Output

When we run the program, the LLM generates a summary of the **first page** of the PDF.

The output will look similar to this:

```
[LLM-generated summary of the first page of ML-Course-Syllabus.pdf]
```

The exact summary depends on the content of the PDF and the model being used, so the generated response may vary.

If we also inspect the loaded documents, we can expect the structure to look like:

```
<class 'list'>
[number of loaded PDF pages]

Page Content:

[Text extracted from the first page]

Metadata:

{
    'source': 'ML-Course-Syllabus.pdf',
    'page': 0,
    ...
}

Summary:

[LLM-generated summary]
```

The important parts are:

- List → load() returns a list of Document objects.
- Number of documents → represents the pages loaded from the PDF.
- Page Content → contains the text extracted from the selected page.
- Metadata → contains information about the source and page.
- Summary → contains the response generated by the LLM.

### How the Code Executes

Now let’s look at the complete execution flow from the PDF file to the final summary.

```
ML-Course-Syllabus.pdf
          ↓
    PyPDFLoader
          ↓
      loader.load()
          ↓
List of Document objects
          ↓
docs[0].page_content
          ↓
    PromptTemplate
          ↓
         LLM
          ↓
  StrOutputParser
          ↓
   Generated Summary
```

The execution can be understood in six steps:

**1. Load the PDF**

`PyPDFLoader` reads `ML-Course-Syllabus.pdf` and processes its pages.

**2. Create Document objects**

The extracted content from the PDF is represented as LangChain `Document` objects, with the page text stored in `page_content` and source information stored in `metadata`.

**3. Select the required content**

The program uses `docs[0].page_content` to retrieve the text from the first page.

**4. Build the prompt**

The extracted page content is inserted into the `{text}` variable of the `PromptTemplate`.

**5. Generate and parse the response**

The formatted prompt is sent to the selected LLM. `StrOutputParser` then converts the model response into a plain string.

**6. Display the summary**

The resulting string is printed as the final summary of the first PDF page.

So the complete flow is:

```
ML-Course-Syllabus.pdf
          ↓
     PyPDFLoader
          ↓
   List[Document]
          ↓
   First Page Content
          ↓
     PromptTemplate
          ↓
   Gemini 2.5 Flash
          ↓
   StrOutputParser
          ↓
       Summary
```

> `PyPDFLoader`**makes it easy to bring PDF content into LangChain by converting each page into a**`Document`**object containing its text and metadata.**

Next, we’ll look at `DirectoryLoader`, which is useful when we want to load multiple files from a directory.

## DirectoryLoader

When we have multiple files stored inside a folder, loading each file individually can quickly become repetitive.

`DirectoryLoader` solves this problem by allowing us to load **multiple documents from a directory** using a single loader.

Instead of doing this:

```
book1.pdf → PyPDFLoader
book2.pdf → PyPDFLoader
book3.pdf → PyPDFLoader
```

we can point `DirectoryLoader` to the folder and let it find and load the files for us.

### Glob Patterns

`DirectoryLoader` uses a **glob pattern** to determine which files should be loaded.

Some commonly used patterns are:

- **"**/*.txt"** → loads all .txt files, including files inside subfolders.
- **"*.pdf"** → loads all .pdf files in the root directory.
- **"data/*.csv"** → loads all .csv files inside the data/ folder.
- **"**/*"** → loads all files of any type from the directory and its subfolders.

Here, `**` means that the search can **recursively go through subfolders**.

### Flow

The basic flow looks like this:

```
Directory
    ↓
DirectoryLoader
    ↓
Find Matching Files
    ↓
Individual Document Loader
    ↓
List[Document]
```

For example, if our `books/` folder contains multiple PDFs:

```
books/
├── book1.pdf
├── book2.pdf
└── book3.pdf
```

we can use `DirectoryLoader` together with `PyPDFLoader` to load all of them.

![Flow showing a books directory containing multiple PDF files being processed by DirectoryLoader and PyPDFLoader into multiple Document objects.](https://miro.medium.com/v2/1*ojINQ7z8RfBO8Q-X7CW0TA.png)

_\_DirectoryLoader finds matching files in a directory and uses the specified loader to convert them into LangChain\_`Document`\_objects.\__

### Example: Loading Multiple PDFs from a Directory

Following the same pattern as our previous loaders, we can use either **ChatOpenAI** or **ChatGoogleGenerativeAI** by changing only the model import and initialization.

```python
# If using ChatOpenAI
# from langchain_openai import ChatOpenAI
# If using ChatGoogleGenerativeAI
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_community.document_loaders import DirectoryLoader, PyPDFLoader
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from dotenv import load_dotenv
load_dotenv()
# Load PDFs from folder
loader = DirectoryLoader(
    path="books",
    glob="*.pdf",
    loader_cls=PyPDFLoader
)
docs = loader.load()
# If using ChatOpenAI
# Initialize ChatOpenAI
# llm = ChatOpenAI(model="gpt-4o-mini")
# If using ChatGoogleGenerativeAI
# Initialize ChatGoogleGenerativeAI
llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")
# Prompt
prompt = PromptTemplate(
    template="""
    Summarize the following document:
    {text}
    """,
    input_variables=["text"],
)
parser = StrOutputParser()
# LCEL Chain
chain = prompt | llm | parser
result = chain.invoke({
    "text": docs[0].page_content
})
print(result)
```

This follows the project implementation: `DirectoryLoader` searches the `books` directory for `.pdf` files and uses `PyPDFLoader` to load them. The resulting documents are then passed into a simple prompt → LLM → parser chain.

### Understanding the Code

The important part is:

```
loader = DirectoryLoader(
    path="books",
    glob="*.pdf",
    loader_cls=PyPDFLoader
)
```

Here:

- **path="books"** → specifies the directory to search.
- **glob="*.pdf"** → selects PDF files in that directory.
- **loader_cls=PyPDFLoader** → tells DirectoryLoader which loader should be used for the matching files.

We then load the documents:

```
docs = loader.load()
```

The result is a collection of `Document` objects.

Since we’re using `PyPDFLoader`, each matching PDF can produce multiple `Document` objects because PDF pages are represented individually.

We can then access the content of one document:

```
docs[0].page_content
```

and pass it into our LCEL chain:

```
chain = prompt | llm | parser

result = chain.invoke({
    "text": docs[0].page_content
})
```

The selected document content is inserted into the prompt, sent to the LLM, and converted into a string by `StrOutputParser`.

### Output

When we run the program, the current implementation prints the generated summary of the first loaded document.

The output will look similar to this:

```
[LLM-generated summary of the first loaded PDF document]
```

The exact summary depends on the document content and the model being used.

If we also inspect the loaded documents, the output can be understood as:

```
<class 'list'>
[number of loaded Document objects]

First Document:

[Content from the first loaded document]

Metadata:

[Metadata associated with the first document]

Summary:

[LLM-generated summary]
```

The important parts are:

- List → load() returns the loaded content as a list of Document objects.
- Number of documents → represents the documents produced from the matching files.
- First Document → contains the text from the first loaded document.
- Metadata → contains information about the source document.
- Summary → contains the response generated by the LLM.

> **The number of**`Document`**objects can be greater than the number of PDF files because**`PyPDFLoader`**processes PDFs page by page. Therefore, a multi-page PDF can contribute multiple**`Document`**objects to the final list.**

### How the Code Executes

Now let’s look at the complete execution flow from the directory to the final summary.

```
books/
   ↓
DirectoryLoader
   ↓
Find *.pdf files
   ↓
PyPDFLoader
   ↓
Process PDF pages
   ↓
List of Document objects
   ↓
docs[0].page_content
   ↓
PromptTemplate
   ↓
LLM
   ↓
StrOutputParser
   ↓
Generated Summary
```

The execution can be understood in six steps:

**1. Select the directory**

`DirectoryLoader` starts by looking inside the `books` directory.

**2. Find matching files**

The `glob="*.pdf"` pattern selects the PDF files that should be processed.

**3. Process the PDFs**

`PyPDFLoader` is used as the loader class, so each matching PDF is processed and its pages are converted into `Document` objects.

**4. Collect the documents**

`loader.load()` returns the resulting documents as a list.

**5. Process the first document**

The program takes `docs[0].page_content` and passes that text into the LCEL chain.

**6. Generate the summary**

The prompt sends the document content to the LLM, and `StrOutputParser` converts the response into a string that is printed as the final summary.

So the complete workflow is:

```
books/
├── book1.pdf
├── book2.pdf
└── book3.pdf
        ↓
DirectoryLoader
        ↓
PyPDFLoader
        ↓
Documents
        ↓
PromptTemplate
        ↓
Gemini 2.5 Flash
        ↓
StrOutputParser
        ↓
Summary
```

### Why Use DirectoryLoader?

`DirectoryLoader` becomes particularly useful when working with a **collection of documents** rather than a single file.

For example, we may have:

- Multiple research papers
- A folder containing company documents
- Several PDF books
- A collection of text files
- Documents belonging to a knowledge base

Instead of creating a separate loader for every file, we can load the matching files from the directory in one step.

> `DirectoryLoader`**lets us load multiple files from a directory and process them using an appropriate Document Loader such as**`PyPDFLoader`**.**

Next, we’ll look at an important difference between `load()`**and**`lazy_load()`, and understand when we might want to load all documents immediately versus load them as they are needed.

## load() vs lazy_load()

When working with Document Loaders, there are two common ways to load documents: `load()` and `lazy_load()`.

The main difference is **when the documents are loaded into memory**.

### `load()`

`load()` uses **eager loading**.

It loads all available documents immediately and returns them as a **list of**`Document`**objects**.

```
docs = loader.load()
```

After this call, all documents have been loaded and are available in memory.

This approach is simple and works well when we are dealing with a **small number of documents**.

### `lazy_load()`

`lazy_load()` uses **lazy loading**.

Instead of loading every document at once, it returns a **generator** that produces documents one at a time as they are needed.

```python
docs = loader.lazy_load()

for document in docs:
    print(document.metadata)
```

This can be useful when working with **large documents or a large number of files**, because we don’t need to load everything into memory at the same time.

The project example with `DirectoryLoader` uses `lazy_load()` to iterate through documents and inspect their metadata.

### The Difference

The simplest way to remember the difference is:

```
load()
  ↓
Load everything
  ↓
List[Document]

lazy_load()
  ↓
Load documents as needed
  ↓
Generator[Document]
```

So:

- **load()** → loads everything upfront.
- **lazy_load()** → produces documents one at a time as they are requested.
- **load()** is convenient for smaller datasets.
- **lazy_load()** is useful when processing a large number of documents or when we want to avoid loading everything at once.

> **Use**`load()`**when you want all documents immediately, and**`lazy_load()`**when you want to process documents incrementally.**

This distinction becomes especially useful when building document-processing and RAG pipelines, where the number of documents can grow significantly.

## `WebBaseLoader`

So far, we have loaded information from **text files, PDF files, and directories**.

But what if the information we need is available on a website?

For example, we may want to load the content of a blog post, a news article, or another public web page into our LangChain pipeline.

This is where `WebBaseLoader` becomes useful.

`WebBaseLoader` is a Document Loader in LangChain used to **load and extract text content from web pages (URLs)**.

It uses **BeautifulSoup** under the hood to parse the HTML and extract the visible text from the page.

### When to Use `WebBaseLoader`

`WebBaseLoader` is a good choice for:

- Blogs
- News articles
- Public websites
- Text-based web pages
- Other primarily static web content

For example, we can provide a web page URL to `WebBaseLoader`, extract its text, and then pass that content to an LLM for tasks such as summarization or analysis.

For example:

```
Web Page URL
      ↓
WebBaseLoader
      ↓
HTML Parsing
      ↓
Extracted Text
      ↓
Document
```

### Limitations

`WebBaseLoader` works best with static web pages.

It has some limitations:

- JavaScript-heavy pages may not be handled well.
- It primarily loads the content available in the page’s HTML.
- Content that appears only after JavaScript executes or the page dynamically renders may not be available.

For JavaScript-heavy pages, a loader such as `SeleniumURLLoader` can be more appropriate.

### Flow

The basic flow looks like this:

```
Website URL
     ↓
WebBaseLoader
     ↓
BeautifulSoup
     ↓
Extract Text
     ↓
Document
```

![Flow showing a website URL being processed by WebBaseLoader, parsed with BeautifulSoup, and converted into a Document containing extracted text.](https://miro.medium.com/v2/1*nOCm_hGCG51A1_6rCwgnTw.png)

_\_WebBaseLoader extracts text from a web page and converts it into a LangChain\_`Document`\_.\__

### Example: Loading a Web Page

We can use `WebBaseLoader` to load a public web page and then pass the extracted content into an LLM.

Following the same pattern as our previous examples, we can use either **ChatOpenAI** or **ChatGoogleGenerativeAI** by changing only the model import and initialization.

```python
# If using ChatOpenAI
# from langchain_openai import ChatOpenAI
# If using ChatGoogleGenerativeAI
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_community.document_loaders import WebBaseLoader
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from dotenv import load_dotenv
load_dotenv()
# Load Web Page
loader = WebBaseLoader(
    "https://example.com"
)
docs = loader.load()
# If using ChatOpenAI
# Initialize ChatOpenAI
# llm = ChatOpenAI(model="gpt-4o-mini")
# If using ChatGoogleGenerativeAI
# Initialize ChatGoogleGenerativeAI
llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")
# Prompt
prompt = PromptTemplate(
    template="Write a summary of the following text:\n\n{text}",
    input_variables=["text"]
)
parser = StrOutputParser()
# LCEL Chain
chain = prompt | llm | parser
result = chain.invoke({
    "text": docs[0].page_content
})
print(result)
```

This example follows the same pattern as our other Document Loader examples. `WebBaseLoader` loads the web page, the extracted text is accessed through `page_content`, and that content is passed into an LCEL chain containing a prompt, the selected LLM, and `StrOutputParser`.

### Understanding the Code

The first step is creating the web page loader:

```
loader = WebBaseLoader("https://example.com")
```

Here, we provide the URL of the web page that we want to load.

We then load the page:

```
docs = loader.load()
```

The `load()` method retrieves the page and returns its content as a list of LangChain `Document` objects.

The actual text extracted from the first document can be accessed using:

```
docs[0].page_content
```

This gives us the text that was extracted from the web page.

We can also inspect the metadata using:

```
docs[0].metadata
```

The extracted content is then passed into the LCEL pipeline:

```
chain = prompt | llm | parser
```

Finally, we invoke the chain:

```
result = chain.invoke({
    "text": docs[0].page_content
})
```

The web page content is inserted into the prompt, sent to the LLM, and the model generates a summary.

### Output

When the program runs, the LLM generates a summary based on the text extracted from the web page.

The output will look similar to this:

```
[LLM-generated summary of the web page]
```

The exact output depends on the web page content and the model being used.

If we inspect the loaded document before generating the summary, the output can be understood as:

```
Document Content:

[Extracted text from the web page]

Metadata:

[Metadata associated with the web page]

Summary:

[LLM-generated summary]
```

The important parts are:

- Document Content → contains the text extracted from the web page.
- Metadata → contains information associated with the loaded web page.
- Summary → contains the final response generated by the LLM.

### How the Code Executes

Now let’s look at the complete execution flow from the web page to the final summary.

```
Web Page URL
     ↓
WebBaseLoader
     ↓
Retrieve Web Page
     ↓
Parse HTML
     ↓
Extract Text
     ↓
Document Object
     ↓
page_content
     ↓
PromptTemplate
     ↓
LLM
     ↓
StrOutputParser
     ↓
Generated Summary
```

The execution can be understood in six steps:

**1. Provide the web page URL**

The URL is passed to `WebBaseLoader`, which identifies the web page that needs to be loaded.

**2. Retrieve and parse the page**

`WebBaseLoader` retrieves the page content and uses BeautifulSoup to parse the HTML.

**3. Create a Document**

The extracted content is converted into a LangChain `Document` object.

**4. Extract the page content**

The program accesses `docs[0].page_content` to obtain the text extracted from the web page.

**5. Generate and parse the response**

The extracted text is inserted into the prompt and sent to the selected LLM. `StrOutputParser` converts the model's response into a plain string.

**6. Display the summary**

The resulting string is stored in `result` and printed as the final summary.

So, the complete process is:

```
Web Page
    ↓
WebBaseLoader
    ↓
Document
    ↓
page_content
    ↓
PromptTemplate
    ↓
LLM
    ↓
StrOutputParser
    ↓
Summary
```

The important idea is that the web page is treated like another data source.

Once its content has been converted into a LangChain `Document`, the rest of the pipeline can work with it in the same way as the documents loaded from text files or PDFs.

### OpenAI or Gemini?

As with our previous examples, we don’t need to change the Document Loader when switching model providers.

Only the model setup changes:

```python
# OpenAI
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4o-mini")
```

or:

```python
# Google Gemini
from langchain_google_genai import ChatGoogleGenerativeAI

llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")
```

The `WebBaseLoader` and the rest of the LCEL workflow remain the same.

> `WebBaseLoader`**allows us to load text-based content from web pages into LangChain**`Document`**objects, making web information available to downstream AI workflows.**

Next, we’ll look at `CSVLoader` and see how structured tabular data can be loaded into LangChain.

## CSVLoader

`CSVLoader` is a document loader in LangChain used to load CSV files into LangChain `Document` objects — **one**`Document`**per row by default**.

This is useful when your data is stored in a structured CSV file and you want to bring each record into a LangChain workflow for further processing, analysis, retrieval, or generation.

### Flow

The basic flow looks like this:

```
CSV File
   ↓
CSVLoader
   ↓
LangChain Document Objects
   ↓
One Document per Row
```

![Flow showing a CSV file being processed by CSVLoader and converted into LangChain Document objects, with each document representing a CSV row.](https://miro.medium.com/v2/1*bp_8Pvgnk28YaTld_Pcn8A.png)

_CSVLoader reads a CSV file and converts its rows into LangChain `Document` objects._

### Example: Loading a CSV File

In our project, we use `CSVLoader` to load the `Social_Network_Ads.csv` dataset and then pass one of the loaded records to an LLM for analysis.

```python
# If using ChatOpenAI
# from langchain_openai import ChatOpenAI

# If using ChatGoogleGenerativeAI
from langchain_google_genai import ChatGoogleGenerativeAI

from langchain_community.document_loaders import CSVLoader
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from dotenv import load_dotenv

load_dotenv()

# Load CSV File
loader = CSVLoader(file_path="Social_Network_Ads.csv")
docs = loader.load()

# If using ChatOpenAI
# Initialize ChatOpenAI
# llm = ChatOpenAI(model="gpt-4o-mini")

# If using ChatGoogleGenerativeAI
# Initialize ChatGoogleGenerativeAI
llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")

# Prompt
prompt = PromptTemplate(
    template="""
    Analyze and summarize the following CSV record:

    {text}
    """,
    input_variables=["text"]
)

parser = StrOutputParser()

# LCEL Chain
chain = prompt | llm | parser

result = chain.invoke({
    "text": docs[0].page_content
})

print(result)
```

### Understanding the Code

**1. Create the**`CSVLoader`

```
loader = CSVLoader(file_path="Social_Network_Ads.csv")
```

Here, we tell LangChain which CSV file we want to load.

**2. Load the CSV data**

```
docs = loader.load()
```

The loader reads the CSV file and converts its rows into LangChain `Document` objects.

We can then access the content of a particular row using:

```
docs[0].page_content
```

**3. Create the LLM workflow**

We use a `PromptTemplate`, an LLM, and `StrOutputParser`:

```
chain = prompt | llm | parser
```

The CSV record is passed into the prompt, processed by the model, and converted into a string using the parser.

**4. Invoke the chain**

```
result = chain.invoke({
    "text": docs[0].page_content
})
```

The first CSV record is inserted into the prompt, sent to the LLM, and the response is converted into a plain string using `StrOutputParser`.

### Output

When the program runs, the LLM generates an analysis and summary of the first CSV record.

The output will look similar to this:

```
Analysis:

[LLM-generated analysis and summary of the first CSV record]
```

The exact response depends on the content of `Social_Network_Ads.csv` and the model being used.

If we inspect the loaded documents as well, the output can be understood as:

```
<class 'list'>
[number of loaded CSV records]

First Record:

[Content of the first CSV record]

Metadata:

[Metadata associated with the first record]

Analysis:

[LLM-generated analysis]
```

The important parts are:

- List → load() returns a list of Document objects.
- Number of records → represents the CSV rows loaded as documents.
- First Record → contains the data from the first CSV row.
- Metadata → contains information associated with the loaded record.
- Analysis → contains the response generated by the LLM.

> **The exact number of documents and metadata values depend on the contents and structure of the CSV file.**

### How the Code Executes

Now let’s look at the complete execution flow from the CSV file to the final analysis.

```
Social_Network_Ads.csv
          ↓
      CSVLoader
          ↓
       load()
          ↓
List of Document objects
          ↓
docs[0].page_content
          ↓
    PromptTemplate
          ↓
         LLM
          ↓
  StrOutputParser
          ↓
   Generated Analysis
```

The execution can be understood in six steps:

**1. Load the CSV file**

`CSVLoader` reads `Social_Network_Ads.csv` and processes its rows.

**2. Create Document objects**

Each CSV row is converted into a LangChain `Document` object.

**3. Select the required record**

The program uses `docs[0].page_content` to retrieve the content of the first loaded record.

**4. Build the prompt**

The record is inserted into the `{text}` variable of the `PromptTemplate`.

**5. Generate and parse the response**

The formatted prompt is sent to the selected LLM. `StrOutputParser` converts the model's response into a plain string.

**6. Display the result**

The resulting string is stored in `result` and printed as the analysis of the CSV record.

So, the complete process is:

```sql
CSV File
   ↓
Read Rows
   ↓
Create Documents
   ↓
Select Record
   ↓
Create Prompt
   ↓
Generate Response
   ↓
Parse Response
   ↓
Print Analysis
```

### Why is CSVLoader Useful?

`CSVLoader` is particularly useful when working with datasets where each row represents an individual record.

For example:

- Dataset analysis — analyze individual records.
- Data processing — transform CSV records into LangChain documents.
- RAG applications — use CSV data as a knowledge source.
- LLM workflows — pass individual records to an LLM for summarization or analysis.

> `CSVLoader`**makes it easy to bring CSV data into LangChain by converting rows into**`Document`**objects that can be processed by downstream AI workflows.**

And with that, we have covered the main Document Loaders in this part — from plain text and PDFs to directories, web pages, and CSV files.

## Key Takeaways

- Document Loaders — Bring data from external sources into LangChain as standardized Document objects.
- **TextLoader** — Loads plain-text files and converts their content into Document objects.
- **PyPDFLoader** — Loads PDF files and creates a Document for each page.
- **DirectoryLoader** — Loads multiple files from a directory using a specified loader.
- **load()** vs **lazy_load()** — load() loads all documents at once, while lazy_load() processes them incrementally.
- **WebBaseLoader** — Extracts text from web pages and converts it into Document objects.
- **CSVLoader** — Loads CSV data into Document objects, with one document per row by default.
- RAG Foundation — Document Loaders form an important first step in a RAG pipeline by bringing external knowledge into LangChain.

> **Document Loaders provide the bridge between external data sources and LangChain, converting different types of data into a common**`Document`**format that can be processed by downstream AI workflows.**

## Conclusion

In this part, we explored **Document Loaders in LangChain** and saw how they provide the first step for bringing external information into an AI application.

We started with the connection between **Document Loaders and RAG**, where external knowledge can be loaded and later processed for retrieval and generation.

We then explored different loaders:

- TextLoader for plain-text files.
- PyPDFLoader for PDF documents.
- DirectoryLoader for loading multiple files from a directory.
- load() and lazy_load() for eager and incremental document loading.
- WebBaseLoader for extracting text from web pages.
- CSVLoader for loading CSV records into Document objects.

The important idea is that although these sources have completely different formats, Document Loaders give them a **common representation** through LangChain’s `Document` objects.

> **Document Loaders turn external data into a format that LangChain can process, making them an essential foundation for building knowledge-based AI applications and RAG systems.**

Now that we know how to bring information into LangChain, the next step is to prepare that information for efficient processing.

**In Part 11, we’ll explore Text Splitters in LangChain and learn how large documents can be divided into smaller, meaningful chunks for downstream AI workflows.**

### What’s Next?

In this part, we explored how **Document Loaders** bring information from different sources into LangChain as standardized `Document` objects. We worked with text files, PDFs, directories, web pages, and CSV files, building an important foundation for working with external knowledge.

But loading a document is only the first step.

Real-world documents can be very large, while LLMs and embedding models work more effectively when information is processed in **smaller, manageable pieces**. This is where **Text Splitting** comes in.

In **Part 11**, we will explore **Text Splitters in LangChain** and learn how large documents can be divided into meaningful chunks for downstream processing, embeddings, semantic search, and RAG.

We will cover four major approaches:

- Length-Based Text Splitters — Split text based on a fixed number of characters or tokens.
- Text-Structured Based Text Splitters — Use RecursiveCharacterTextSplitter to preserve the natural structure of text while creating chunks.
- Document-Structured Based Text Splitters — Split structured content such as Markdown and Python code using language-specific separators.
- Semantic Meaning Based Text Splitters — Create chunks based on the semantic similarity of the content rather than only its length or structure.

We’ll also see why **chunk size and chunk overlap** matter, and how different splitting strategies can produce very different chunks from the same document.

This will take us one step closer to building effective **RAG pipelines**, where documents are loaded, split into meaningful chunks, converted into embeddings, and eventually retrieved as relevant context for an LLM.

> **Series:**Generative AI usingLangChain — Part 10 of 18

## Connect with me

**_Connect with me on_**[**_LinkedIn_**](https://www.linkedin.com/in/shubhamnagar234/)**_,_**[**_GitHub_**](https://github.com/shubhamnagar234)**_,_**[**_X (Twitter)_**](https://x.com/nagarshubham234)**_, or explore my_**[**_Portfolio_**](https://shubhamnagar234.vercel.app/)**_._**
