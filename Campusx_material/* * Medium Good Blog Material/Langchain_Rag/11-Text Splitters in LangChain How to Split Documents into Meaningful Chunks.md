---
title: "Text Splitters in LangChain: How to Split Documents into Meaningful Chunks — Part 11"
author: Shubham Nagar
author_url: "https://medium.com/@shubhamnagar234"
published: 2026-09-26
source: Medium
source_url: "https://medium.com/@shubhamnagar234/text-splitters-in-langchain-how-to-split-documents-into-meaningful-chunks-part-11-c451aaa7c4a5"
reading_time: 27 min read
---

# Text Splitters in LangChain: How to Split Documents into Meaningful Chunks — Part 11

> A beginner-friendly guide to text splitting, chunk size, chunk overlap, and different strategies for creating useful chunks for AI applications.

In the previous part, we learned how **Document Loaders** bring information from text files, PDFs, web pages, and CSV files into LangChain as `Document` objects.

But loading a document is only the beginning.

> Real-world documents can be very large. Feeding an entire document directly into an LLM or embedding model is often inefficient, and large pieces of text may not be ideal for tasks such as semantic search and retrieval.
>
> So we need another step:
>
> **_How do we break a large document into smaller, meaningful pieces without losing important context?_**
>
> This is where **Text Splitters** come in.

In this part, we’ll understand how LangChain splits large text into smaller chunks and explore different strategies for doing it. The text splitting as breaking large pieces of text such as articles, PDFs, HTML pages, or books into smaller, manageable chunks that LLMs can handle effectively.

We will also see how different splitting strategies behave and why **chunk size** and **chunk overlap** matter.

## Overview

- What is Text Splitting?
- Why Do We Need Text Splitting?
- Types of Text Splitters
- Length-Based Text Splitters
- Text-Structured Based Text Splitters
- Document-Structured Based Text Splitters
- Semantic Meaning Based Text Splitters
- Key Takeaways
- Conclusion
- What’s Next?

## What is Text Splitting?

**Text Splitting** is the process of breaking large pieces of text into smaller, manageable pieces called **chunks**.

Documents such as books, PDFs, articles, and web pages can contain thousands of words. Instead of treating the entire document as one large piece of text, we divide it into smaller chunks that can be processed more effectively.

A simple example looks like this:

```
Large Document
      ↓
  Text Splitter
      ↓
 ┌──────┬──────┬──────┬──────┐
 ↓      ↓      ↓      ↓      ↓
Chunk 1 Chunk 2 Chunk 3 Chunk 4 ...
```

These chunks can then be used for downstream tasks such as:

- Embeddings — converting smaller pieces of text into vectors.
- Semantic Search — finding focused and relevant information.
- Summarization — processing content in manageable pieces.
- RAG — retrieving relevant chunks and providing them as context to an LLM.

![Diagram showing a large document being divided by a text splitter into multiple smaller text chunks.](https://miro.medium.com/v2/1*h5eegpRLRr-yFaBhUpRQmA.png)

_Text splitting breaks a large document into smaller chunks that can be processed by downstream AI workflows._

## Why Do We Need Text Splitting?

There are several reasons why text splitting is an important step in an LLM application.

**1. Overcoming Model Limitations**

LLMs and embedding models have limitations on how much text they can process at once.

Splitting allows us to work with documents that would otherwise be too large to process as a single input.

**2. Improving Downstream Tasks**

Smaller and focused chunks can improve several LLM-powered tasks:

- Embedding — smaller chunks can produce more useful representations.
- Semantic Search — retrieved results can point to focused information instead of large amounts of unrelated text.
- Summarization — processing smaller pieces can help reduce topic drift.

**3. Optimizing Computational Resources**

Working with smaller chunks can be more memory-efficient and can allow processing tasks to be handled more effectively.

> **Text splitting helps transform large documents into manageable pieces that are easier to process, search, embed, and retrieve.**

## Types of Text Splitters

LangChain provides different approaches for splitting text. The main categories covered in this part are:

1. Length-Based Text Splitters
2. Text-Structured Based Text Splitters
3. Document-Structured Based Text Splitters
4. Semantic Meaning Based Text Splitters

![The four major approaches to text splitting covered in LangChain: length-based, text-structured, document-structured, and semantic meaning-based splitting.](https://miro.medium.com/v2/1*mC2dsqpJjV-lNa-lH46sEA.png)

_The four major approaches to text splitting covered in LangChain: length-based, text-structured, document-structured, and semantic meaning-based splitting._

## 1. Length-Based Text Splitters

**Length-Based Text Splitters** are the simplest approach to text splitting. They divide a large piece of text based on a **fixed number of characters or tokens**.

Instead of considering the meaning or structure of the text, the splitter primarily focuses on the size of each chunk.

For example, if we set `chunk_size=50`, the text is divided into chunks based on that configured size.

Two important parameters control this process:

- **chunk_size** — determines the maximum size of each chunk.
- **chunk_overlap** — determines how much content from the previous chunk is retained in the next chunk.

### Why Do We Need `chunk_size` and `chunk_overlap`?

Consider a long piece of text:

```
This is a long document containing information
about Generative AI, language models, embeddings,
RAG systems, and many other concepts...
```

If we split it into smaller pieces, we might get:

```
Chunk 1 → This is a long document containing information
Chunk 2 → about Generative AI, language models, embeddings
Chunk 3 → RAG systems, and many other concepts...
```

The **chunk size** controls how much text goes into each chunk.

Without overlap, the chunks are independent:

```
Chunk 1 | Chunk 2 | Chunk 3
```

With overlap, some content is shared between neighboring chunks:

```
Chunk 1
       └── shared content ──┐
                            ↓
                         Chunk 2
                                └── shared content ──┐
                                                     ↓
                                                  Chunk 3
```

This overlap can help retain context when information near a chunk boundary is important.

### Flow

The basic flow of length-based text splitting looks like this:

```
Large Text
    ↓
Length-Based Text Splitter
    ↓
Check Chunk Size
    ↓
Split Text
    ↓
Chunk 1
Chunk 2
Chunk 3
...
```

![Diagram showing a large text being divided into multiple smaller chunks using a length-based text splitter.](https://miro.medium.com/v2/1*TZMf1xje6uce1SCP_B-ZSQ.png)

_Length-based text splitting divides a large piece of text into smaller chunks according to a configured chunk size._

### Example: Character-Based Text Splitting

In our project, we use `CharacterTextSplitter` to demonstrate length-based text splitting.

The splitter divides the text according to a configured `chunk_size`. In this example, the chunk size is `50`, the overlap is `0`, and an empty separator is used.

```python
from langchain_text_splitters import CharacterTextSplitter

text = """
Generative AI is transforming the way people create content.
It can generate text, images, code, audio, and videos with remarkable quality.
Large language models learn patterns from massive datasets and use that knowledge to produce human-like responses.
Businesses use Generative AI for chatbots, content creation, software development, and customer support.
"""

splitter = CharacterTextSplitter(
    chunk_size=50,
    chunk_overlap=0,
    separator=""
)

result = splitter.split_text(text)

print(result)
```

This example focuses only on **splitting the text**. Unlike the Document Loader examples in Part 10, we don’t need an LLM here because the purpose is to see how the original text is divided into chunks.

### Understanding the Code

We first import `CharacterTextSplitter`:

```python
from langchain_text_splitters import CharacterTextSplitter
```

This class allows us to split text according to a configured character-based size.

Next, we define the text that we want to split:

```
text = """
Generative AI is transforming the way people create content.
...
"""
```

We then create the splitter:

```
splitter = CharacterTextSplitter(
    chunk_size=50,
    chunk_overlap=0,
    separator=""
)
```

Here:

- **chunk_size=50** → sets the configured size of each chunk.
- **chunk_overlap=0** → means there is no overlap between consecutive chunks.
- **separator=""** → tells the splitter to use an empty separator for this example.

The actual splitting happens here:

```
result = splitter.split_text(text)
```

`split_text()` takes the original text and returns the resulting chunks.

Finally, we print the chunks:

```python
print(result)
```

### Output

When we run the program, `result` contains the text after it has been divided into smaller chunks.

The output will look similar to:

```
[
    'Generative AI is transforming the way people create content.',
    'It can generate text, images, code, audio, and videos...',
    'Large language models learn patterns from massive datasets...',
    'Businesses use Generative AI for chatbots, content creation...'
]
```

The exact chunk boundaries depend on the splitter configuration and the input text.

The important thing is that instead of receiving one large string, we now have a **list of smaller text chunks**.

```
Original Text
      ↓
Text Splitter
      ↓
[
  Chunk 1,
  Chunk 2,
  Chunk 3,
  ...
]
```

### How the Code Executes

Now let’s look at what happens when the program runs from beginning to end.

**1. Define the input text**

The program starts with a large piece of text stored in the `text` variable.

**2. Configure the splitter**

`CharacterTextSplitter` is initialized with a `chunk_size` of `50`, no overlap, and an empty separator.

**3. Split the text**

The following statement starts the splitting process:

```
result = splitter.split_text(text)
```

The splitter processes the input according to the configured settings and creates smaller chunks.

**4. Store the chunks**

The resulting chunks are stored in the `result` variable as a list.

**5. Display the chunks**

Finally:

```python
print(result)
```

prints the generated list of chunks to the terminal.

### Complete Flow

The complete execution can be represented as:

```python
Original Text
      ↓
CharacterTextSplitter
      ↓
chunk_size = 50
chunk_overlap = 0
separator = ""
      ↓
split_text()
      ↓
List of Text Chunks
      ↓
print(result)
```

Or, more simply:

```
Large Text
    ↓
Configure Splitter
    ↓
Split Text
    ↓
Create Chunks
    ↓
Store as List
    ↓
Print Chunks
```

### Applying Length-Based Splitting to PDF Documents

So far, we have seen how `CharacterTextSplitter` can divide a plain string into smaller chunks.

But in real-world applications, the input often comes from a **Document Loader**.

For example, in Part 10, we used `PyPDFLoader` to load PDF files. Once the PDF is loaded, we can pass those `Document` objects to a text splitter and divide their content into smaller chunks.

This is exactly what the following example demonstrates.

### Example

```python
from langchain_text_splitters import CharacterTextSplitter
from langchain_community.document_loaders import PyPDFLoader

loader = PyPDFLoader('ML-Course-Syllabus.pdf')

docs = loader.load()

splitter = CharacterTextSplitter(
    chunk_size=100,
    chunk_overlap=0,
    separator=''
)

result = splitter.split_documents(docs)

print(result[1].page_content)
```

### Understanding the Code

First, we import `CharacterTextSplitter`:

```python
from langchain_text_splitters import CharacterTextSplitter
```

This is the length-based text splitter we used in the previous example.

We also import `PyPDFLoader`:

```python
from langchain_community.document_loaders import PyPDFLoader
```

This allows us to load the PDF file.

Next, we create the PDF loader:

```
loader = PyPDFLoader('ML-Course-Syllabus.pdf')
```

Here, `ML-Course-Syllabus.pdf` is the PDF that we want to process.

We then load the PDF:

```
docs = loader.load()
```

The PDF is converted into a collection of LangChain `Document` objects.

Now we create our text splitter:

```
splitter = CharacterTextSplitter(
    chunk_size=100,
    chunk_overlap=0,
    separator=''
)
```

Here:

- **chunk_size=100** → configures the chunk size for the splitting process.
- **chunk_overlap=0** → means there is no overlap between consecutive chunks.
- **separator=''** → uses an empty separator for this example.

The important difference from the previous example is that we are now working with **documents**, rather than a plain string.

Therefore, instead of calling `split_text()`, we use:

```
result = splitter.split_documents(docs)
```

`split_documents()` takes the loaded `Document` objects and returns the resulting smaller `Document` chunks.

Finally:

```python
print(result[1].page_content)
```

prints the `page_content` of the second chunk.

### Output

The output will contain the text content of the second generated chunk from the PDF.

The exact text depends on the contents of `ML-Course-Syllabus.pdf` and how the splitter divides that document.

Conceptually:

```
PDF
 ↓
PyPDFLoader
 ↓
Document Objects
 ↓
CharacterTextSplitter
 ↓
Smaller Document Chunks
 ↓
result[1].page_content
 ↓
Text from the Second Chunk
```

### How the Code Executes

**1. Load the PDF**

`PyPDFLoader` reads `ML-Course-Syllabus.pdf`.

**2. Create Document objects**

```
docs = loader.load()
```

The loaded PDF content is represented as LangChain `Document` objects.

**3. Configure the splitter**

`CharacterTextSplitter` is configured with a chunk size of `100` and zero overlap.

**4. Split the documents**

```
result = splitter.split_documents(docs)
```

The splitter processes the loaded documents and creates smaller document chunks.

**5. Access a chunk**

```
result[1]
```

accesses the second chunk in the resulting list.

**6. Access its content**

```
result[1].page_content
```

retrieves the actual text stored inside that `Document`.

### Complete Flow

```
ML-Course-Syllabus.pdf
        ↓
   PyPDFLoader
        ↓
   loader.load()
        ↓
LangChain Document Objects
        ↓
CharacterTextSplitter
        ↓
chunk_size = 100
chunk_overlap = 0
separator = ""
        ↓
split_documents()
        ↓
Smaller Document Chunks
        ↓
result[1].page_content
        ↓
Text from Second Chunk
```

> **Length-based text splitters provide a simple way to divide large text into smaller chunks using a fixed size. Whether working with plain text or LangChain**`Document`**objects loaded from sources such as PDFs,**`chunk_size`**and**`chunk_overlap`**control how those chunks are created, while**`split_text()`**is used for strings and**`split_documents()`**is used for documents.**

Next, we’ll move to **Text-Structured Based Text Splitters**, where the splitter considers the natural structure of the text instead of relying only on a fixed length.

## 2. Text-Structured Based Text Splitters

Length-based splitting is simple, but it has an important limitation: it does not understand the **structure of the text**.

If we only focus on a fixed length, we may end up splitting text at an inconvenient point, even when the text has a natural boundary such as a paragraph, sentence, or word.

This is where **Text-Structured Based Text Splitters** become useful.

A text-structured splitter considers the hierarchy of the text while creating chunks. In LangChain, the commonly used implementation is `RecursiveCharacterTextSplitter`, which tries to preserve the natural structure of the text by progressively considering separators such as paragraphs, lines, words, and characters. The project describes this as the most recommended approach for general text.

### How Does Text-Structured Splitting Work?

Instead of immediately cutting the text at a fixed character position, the splitter follows a hierarchy:

```
Paragraph
    ↓
Line
    ↓
Word
    ↓
Character
```

The splitter first tries to keep larger structures together. If a chunk is still larger than the configured `chunk_size`, it moves to a smaller structural level.

For example:

```
Original Text
      ↓
Check Paragraph
      ↓
Check Line
      ↓
Check Word
      ↓
Check Character
      ↓
Final Chunks
```

This recursive approach allows the splitter to create smaller chunks while trying to preserve as much natural text structure as possible.

### Understanding `chunk_size` with Text-Structured Splitting

To understand how `RecursiveCharacterTextSplitter` behaves, let's use the same text with three different `chunk_size` values:

- **chunk_size = 10** → very small chunks
- **chunk_size = 25** → medium-sized chunks
- **chunk_size = 50** → larger chunks

As we **increase the**`chunk_size`, the splitter is allowed to keep more text together, resulting in **fewer and larger chunks**.

### `chunk_size = 10`

With a very small chunk size, the existing lines are too large to fit.

The splitter therefore moves further down the hierarchy:

```
Line
 ↓
Word
 ↓
Character
```

This produces smaller chunks.

**Result:** More chunks with less text in each chunk.

![Diagram showing RecursiveCharacterTextSplitter with chunk size 10 recursively splitting lines into smaller word- and character-level chunks.](https://miro.medium.com/v2/1*bGL9z5pxNRK97WMdmMyOOA.png)

_With `chunk\_size = 10`, longer lines are recursively split into smaller pieces to satisfy the size constraint._

### `chunk_size = 25`

Now we **increase** the chunk size from 10 to 25.

The individual lines in our example are already within the allowed size, so they can remain intact:

```
Chunk 1 → My name is Shubham
Chunk 2 → I am 25 years old
Chunk 3 → I live in Jaipur
Chunk 4 → How are you
```

**Result:** Each line can remain as its own chunk.

![Diagram showing RecursiveCharacterTextSplitter with chunk size 25 where each line fits within the configured chunk size.](https://miro.medium.com/v2/1*6NPiOd0s7J3u2ywfvJdd6w.png)

_With `chunk\_size = 25`, each line fits within the allowed size, so the lines remain as individual chunks._

### `chunk_size = 50`

Now we **increase the chunk size again**, from 25 to 50.

Because more text can now fit into a single chunk, consecutive lines can be combined:

```
Chunk 1 → My name is Shubham
          I am 25 years old

Chunk 2 → I live in Jaipur
          How are you
```

The first two lines contain **34 characters**, while the next two contain **28 characters**, so both combinations fit within the limit of 50.

**Result:** Fewer chunks with more context in each chunk.

![Diagram showing RecursiveCharacterTextSplitter with chunk size 50 combining consecutive lines into two larger chunks.](https://miro.medium.com/v2/1*KnsLTjRDHhQcxTqmO5iIuQ.png)

_With `chunk\_size = 50`, multiple lines can be combined into larger chunks while staying within the configured limit._

### The Key Pattern

```
chunk_size = 10
        ↓
Smaller chunks
More chunks
        ↓
chunk_size = 25
        ↓
Larger chunks
Fewer chunks
        ↓
chunk_size = 50
        ↓
Even larger chunks
Even fewer chunks
```

> **As**`chunk_size`**increases, the splitter can keep more text together, resulting in fewer chunks with more context per chunk.**

And then we can move into the actual project code, which uses `chunk_size=500` and `chunk_overlap=0`.

### Example: `RecursiveCharacterTextSplitter`

Now let’s implement text-structured splitting in LangChain.

The project uses `RecursiveCharacterTextSplitter` with a `chunk_size` of `500` and `chunk_overlap` of `0`. It then calls `split_text()` to create the chunks and prints both the number of chunks and the resulting list.

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

text = """
Generative AI is transforming the way people create content.
It can generate text, images, code, audio, and videos with remarkable quality.
Large language models learn patterns from massive datasets and use that knowledge to produce human-like responses.
Businesses use Generative AI for chatbots, content creation, software development, and customer support.
"""

# Initialize the splitter
splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=0,
)

# Perform the split
chunks = splitter.split_text(text)

print(len(chunks))
print(chunks)
```

### Understanding the Code

First, we import `RecursiveCharacterTextSplitter`:

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter
```

This is the text-structured splitter that recursively considers different levels of text structure.

Next, we define the input text:

```
text = """
Generative AI is transforming the way people create content.
It can generate text, images, code, audio, and videos with remarkable quality.
Large language models learn patterns from massive datasets and use that knowledge to produce human-like responses.
Businesses use Generative AI for chatbots, content creation, software development, and customer support.
"""
```

We then initialize the splitter:

```
splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=0,
)
```

Here:

- **chunk_size=500** → defines the maximum target size for each chunk.
- **chunk_overlap=0** → means no content is intentionally carried over between consecutive chunks.

The actual splitting happens here:

```
chunks = splitter.split_text(text)
```

The splitter recursively processes the text and creates a list of chunks.

Finally:

```python
print(len(chunks))
print(chunks)
```

prints the number of generated chunks followed by the chunks themselves.

### Output

The first line prints the **number of chunks**:

```
1
```

The second line prints the generated chunks:

```
[
    "Generative AI is transforming the way people create content.
    It can generate text, images, code, audio, and videos with remarkable quality.
    Large language models learn patterns from massive datasets and use that knowledge to produce human-like responses.
    Businesses use Generative AI for chatbots, content creation, software development, and customer support."
]
```

In this example, the configured `chunk_size` is large enough to keep the entire input text together as a single chunk.

### How the Code Executes

Let’s follow the execution step by step.

**1. Define the text**

The input text is stored in the `text` variable.

**2. Initialize the recursive splitter**

```
splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=0,
)
```

The splitter is configured with the desired chunk size and overlap.

**3. Pass the text to the splitter**

```
chunks = splitter.split_text(text)
```

This starts the text-splitting process.

**4. Check the text structure**

The recursive splitter attempts to split the text using larger structural boundaries first.

If a piece is still too large, it recursively moves toward smaller separators.

Conceptually, the splitter tries to preserve larger text structures first and moves toward smaller units when necessary:

```
Larger Text Structure
        ↓
Paragraphs
        ↓
Lines
        ↓
Words
        ↓
Characters
```

**5. Create the final chunks**

Once the pieces satisfy the configured size, they are stored in the `chunks` list.

**6. Display the result**

```python
print(len(chunks))
print(chunks)
```

The program prints the number of chunks and their contents.

### Complete Flow

The complete process can be represented as:

```
Original Text
      ↓
RecursiveCharacterTextSplitter
      ↓
chunk_size = 500
chunk_overlap = 0
      ↓
Check Text Structure
      ↓
Paragraph
      ↓
Line
      ↓
Word
      ↓
Character
      ↓
Create Final Chunks
      ↓
chunks
      ↓
Print Number of Chunks
      ↓
Print Chunk Contents
```

The key difference from length-based splitting is the **decision process used to create the chunks**:

```
Length-Based
     ↓
Fixed Size
     ↓
Create Chunks

Text-Structured
     ↓
Text Structure
     ↓
Recursively Split
     ↓
Create Chunks
```

> `RecursiveCharacterTextSplitter` creates chunks by recursively trying to preserve the natural structure of the text. As `chunk_size` increases, more text can be kept together, while `chunk_overlap` controls how much context is shared between consecutive chunks.

Next, we’ll look at **Document-Structured Based Text Splitters**, where the splitter goes one step further by understanding the structure of specific document formats such as **Markdown and Python code**.

## 3. Document-Structured Based Text Splitters

Text-structured splitting works well for general text because it tries to preserve the natural hierarchy of the content.

But not all text is just paragraphs and sentences.

Real-world applications often work with **structured documents** such as:

- Python code
- Markdown documents
- HTML pages
- Other formats with their own structural elements

For these documents, we can do better by using a splitter that understands the **specific structure of the document format**.

This is where **Document-Structured Based Text Splitters** come in.

A document-structured splitter uses **language-specific separators** to split content according to the structure of the document. For example, Python code can be split around class and function definitions, while Markdown can be split around headings and code blocks. The project describes this approach for structured formats such as Python, HTML, and Markdown.

### How Does Document-Structured Splitting Work?

Instead of treating the entire document as ordinary text, the splitter first considers the structure specific to that format.

For example, a Markdown document can contain:

```
Heading
   ↓
Paragraph
   ↓
List
   ↓
Code Block
```

Similarly, Python code has its own structure:

```
Class
   ↓
Function
   ↓
Statements
   ↓
Lines
   ↓
Characters
```

The idea is to preserve these meaningful structures as much as possible when creating chunks.

### Example 1: Splitting a Markdown Document

Let’s start with a Markdown document.

Our example represents a simple **Smart Student Tracker** project containing headings, paragraphs, lists, and a code block.

The project uses `RecursiveCharacterTextSplitter.from_language()` with `Language.MARKDOWN`, a `chunk_size` of `200`, and `chunk_overlap` of `0`.

~~~python
from langchain_text_splitters import RecursiveCharacterTextSplitter, Language

text = """
# Project Name: Smart Student Tracker

A simple Python-based project to manage and track student data, including their grades, age, and academic status.

## Features
- Add new students with relevant info
- View student details
- Check if a student is passing
- Easily extendable class-based design

## 🛠 Tech Stack
- Python 3.10+
- No external dependencies

## Getting Started
1. Clone the repo  
   ```bash
   git clone https://github.com/your-username/student-tracker.git
"""

# Initialize the splitter
splitter = RecursiveCharacterTextSplitter.from_language(
    language=Language.MARKDOWN,
    chunk_size=200,
    chunk_overlap=0,
)

# Perform the split
chunks = splitter.split_text(text)

print(len(chunks))
print(chunks[0])
~~~

### Understanding the Code

First, we import both `RecursiveCharacterTextSplitter` and `Language`:

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter, Language
```

`RecursiveCharacterTextSplitter` performs the recursive splitting, while `Language` allows us to specify the structure of the document we are working with.

Next, we define our Markdown document:

```
text = """
# Project Name: Smart Student Tracker

A simple Python-based project to manage and track student data...
...
```

The important part is that this is not just plain text. It contains Markdown-specific elements such as:

- **#** headings
- **##** headings
- List items
- Code blocks

We then create the splitter:

```
splitter = RecursiveCharacterTextSplitter.from_language(
    language=Language.MARKDOWN,
    chunk_size=200,
    chunk_overlap=0,
)
```

Here:

- **language=Language.MARKDOWN** → tells the splitter that the input follows Markdown structure.
- **chunk_size=200** → defines the target size for each chunk.
- **chunk_overlap=0** → means no overlap is intentionally maintained between consecutive chunks.

The important difference from the previous section is the use of:

```
RecursiveCharacterTextSplitter.from_language()
```

Instead of using the general-purpose splitter directly, we tell it which document language we are processing.

The actual splitting happens here:

```
chunks = splitter.split_text(text)
```

Finally:

```python
print(len(chunks))
print(chunks[0])
```

prints the number of generated chunks and the first chunk.

### Output

The first line displays the number of chunks generated from the Markdown document:

```
<number of chunks>
```

The second line displays the first chunk:

```
[
    "# Project Name: Smart Student Tracker",
    ...
]
```

The exact chunk content depends on the Markdown structure and the configured `chunk_size`.

The important point is that the splitter can use **Markdown-specific structure** when deciding where to split the document.

### How the Code Executes

**1. Define the Markdown document**

The Markdown content is stored in the `text` variable.

**2. Specify the document language**

```
language=Language.MARKDOWN
```

This tells LangChain to use the separators associated with Markdown.

**3. Configure the chunk size**

```
chunk_size=200
```

The splitter attempts to create chunks around the configured size.

**4. Apply Markdown-aware splitting**

```
chunks = splitter.split_text(text)
```

The splitter recursively considers Markdown-specific boundaries.

Conceptually:

```
Markdown Document
       ↓
Markdown Headings
       ↓
Code Blocks
       ↓
Other Markdown Structures
       ↓
Lines
       ↓
Characters
       ↓
Final Chunks
```

**5. Store the resulting chunks**

The generated chunks are stored in the `chunks` list.

**6. Display the result**

```python
print(len(chunks))
print(chunks[0])
```

The program prints the number of chunks and the first chunk.

### Complete Flow

```
Markdown Document
        ↓
RecursiveCharacterTextSplitter
        ↓
Language.MARKDOWN
        ↓
Markdown-Specific Separators
        ↓
Headings / Code Blocks / Other Structures
        ↓
Recursive Splitting
        ↓
Final Chunks
        ↓
chunks
        ↓
Print Chunk Count
        ↓
Print First Chunk
```

![Diagram showing a Markdown document being split according to headings, lists, paragraphs, and code blocks into final chunks.](https://miro.medium.com/v2/1*I7i3s3QhxgvPV_pOs5_mHA.png)

_Markdown-aware splitting uses the structure of a Markdown document to create meaningful chunks._

> **When working with Markdown, specifying**`Language.MARKDOWN`**allows**`RecursiveCharacterTextSplitter`**to use Markdown-aware separators instead of treating the document as ordinary text.**

### Example 2: Splitting Python Code

Document-structured splitting becomes even more useful when working with **source code**.

Code has a very different structure from ordinary text.

For example, Python code contains:

```
Class
 ↓
Methods
 ↓
Statements
 ↓
Lines
```

If we split code randomly, we could separate related pieces of logic and make the resulting chunks harder to understand.

Instead, we can tell LangChain that our document contains **Python code**.

The project uses `RecursiveCharacterTextSplitter.from_language()` with `Language.PYTHON`, `chunk_size=300`, and `chunk_overlap=0`.

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter, Language

text = """
class Student:
    def __init__(self, name, age, grade):
        self.name = name
        self.age = age
        self.grade = grade  # Grade is a float (like 8.5 or 9.2)

    def get_details(self):
        return self.name"

    def is_passing(self):
        return self.grade >= 6.0

# Example usage
student1 = Student("Aarav", 20, 8.2)
print(student1.get_details())

if student1.is_passing():
    print("The student is passing.")
else:
    print("The student is not passing.")
"""

# Initialize the splitter
splitter = RecursiveCharacterTextSplitter.from_language(
    language=Language.PYTHON,
    chunk_size=300,
    chunk_overlap=0,
)

# Perform the split
chunks = splitter.split_text(text)

print(len(chunks))
print(chunks[1])
```

> **Note:**The project source contains `return self.name"` with an extra quotation mark. The code above preserves the project example as provided; if you run it directly, that quotation mark needs to be removed for valid Python syntax.

### Understanding the Code

The imports are the same as the Markdown example:

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter, Language
```

The difference is the language we specify.

First, we define a Python program containing a class, methods, and example usage:

```python
text = """
class Student:
    def __init__(self, name, age, grade):
        ...
"""
```

We then configure the splitter:

```
splitter = RecursiveCharacterTextSplitter.from_language(
    language=Language.PYTHON,
    chunk_size=300,
    chunk_overlap=0,
)
```

Here:

- **language=Language.PYTHON** → tells the splitter that the input is Python code.
- **chunk_size=300** → defines the target size of each chunk.
- **chunk_overlap=0** → means no overlap is intentionally maintained.

The splitting is performed with:

```
chunks = splitter.split_text(text)
```

Finally:

```python
print(len(chunks))
print(chunks[1])
```

prints the number of generated chunks and the second chunk.

### Output

The first line prints the number of generated chunks:

```
<number of chunks>
```

The second line prints the second chunk from the Python source:

```java
class Student:
    ...
```

The exact contents depend on how the Python structure fits within the configured `chunk_size`.

The important point is that the splitter uses **Python-specific separators** to make the resulting chunks more meaningful for downstream processing.

### How the Code Executes

**1. Define the Python source code**

The complete Python program is stored as a string.

**2. Specify Python as the document language**

```
language=Language.PYTHON
```

This tells LangChain to use Python-specific splitting rules.

**3. Configure the splitter**

```
chunk_size=300
chunk_overlap=0
```

The splitter is configured to create chunks around the specified size without intentional overlap.

**4. Apply Python-aware splitting**

```
chunks = splitter.split_text(text)
```

The splitter recursively considers structures in the Python code.

Conceptually:

```
Python Code
     ↓
Class Definitions
     ↓
Function / Method Definitions
     ↓
Normal Lines
     ↓
Spaces
     ↓
Characters
     ↓
Final Chunks
```

**5. Store the chunks**

The resulting pieces of code are stored in the `chunks` list.

**6. Display the second chunk**

```python
print(chunks[1])
```

The program retrieves and prints the second generated chunk.

### Complete Flow

```
Python Source Code
        ↓
RecursiveCharacterTextSplitter
        ↓
Language.PYTHON
        ↓
Python-Specific Separators
        ↓
Classes / Functions / Lines
        ↓
Recursive Splitting
        ↓
Final Code Chunks
        ↓
chunks
        ↓
Print Chunk Count
        ↓
Print Second Chunk
```

![Diagram showing Python source code being split using class definitions, functions, lines, and smaller structures into final code chunks.](https://miro.medium.com/v2/1*YGBgLNVcPele5PSPTSQNOQ.png)

_Python-aware splitting uses code structure such as classes and functions to create more meaningful code chunks._

> **Document-structured text splitters make text splitting more meaningful by using the structure of the source format. For example,**`Language.MARKDOWN`**applies Markdown-aware splitting, while**`Language.PYTHON`**applies Python-aware splitting.**

### Complete Concept

We can now compare the three approaches we’ve covered:

```
Length-Based
     ↓
Fixed Size
     ↓
Split Text

Text-Structured
     ↓
General Text Structure
     ↓
Recursive Splitting
     ↓
Create Chunks

Document-Structured
     ↓
Specific Document Structure
     ↓
Language-Specific Separators
     ↓
Recursive Splitting
     ↓
Create Meaningful Chunks
```

The project demonstrates this approach with **Markdown and Python**, while identifies structured formats such as **HTML** as suitable for language-specific splitting.

> **Document-structured text splitters use the structure of a specific document format to create more meaningful chunks. By specifying a language such as**`Language.MARKDOWN`**or**`Language.PYTHON`**,**`RecursiveCharacterTextSplitter`**can use language-specific separators to preserve important document or code structure while splitting.**

Next, we’ll look at **Semantic Meaning Based Text Splitters**, where the splitting strategy moves beyond length and document structure and instead uses the **meaning of the text** to determine where one chunk should end and another should begin.

## 4. Semantic Meaning Based Text Splitters

The previous approaches mainly focused on **length** or **document structure** when deciding where to split text.

But what if we want to split text based on **what the text actually means**?

This is where **Semantic Meaning Based Text Splitters** come in.

Semantic splitting is an **experimental approach** that uses the semantic similarity between pieces of text rather than relying only on a fixed chunk size. The goal is to group sentences that are semantically related into the same chunk.

For example, consider a document containing two different topics:

```
Generative AI is transforming the way people create content...
Large language models learn patterns from massive datasets...
Businesses use Generative AI for chatbots...

Cricket is one of the most popular sports in the world...
It is played between two teams of eleven players...
Major tournaments like the ICC Cricket World Cup...
```

A semantic splitter can recognize that the first group of sentences is about **Generative AI**, while the second group is about **Cricket**.

Instead of asking:

> **“Where should I split based on the number of characters?”**

it asks:

> **“Where does the meaning of the text change significantly?”**

### How Does Semantic Meaning Based Splitting Work?

The basic idea is:

```
Input Text
    ↓
Split into Sentences
    ↓
Create Embeddings
    ↓
Compare Semantic Similarity
    ↓
Identify Meaningful Breakpoints
    ↓
Group Related Sentences
    ↓
Final Chunks
```

The process can be understood in four major steps:

**1. Sentence Splitter**

The input text is first divided into individual sentences.

**2. Embedding Model**

Each sentence is converted into a numerical vector called an **embedding**.

These vectors represent the semantic meaning of the sentences.

**3. Semantic Similarity**

The embeddings are compared to determine how semantically similar neighboring sentences are.

**4. Group into Chunks**

When the semantic difference between sentences becomes large enough, the splitter identifies a breakpoint and starts a new chunk.

![Diagram showing input text split into sentences, converted into embeddings, compared using semantic similarity, and grouped into AI and Cricket topic chunk](https://miro.medium.com/v2/1*3brOiAhR-KsRYZS-hVOS8Q.png)

_Semantic meaning based splitting uses sentence embeddings and semantic similarity to group related sentences into meaningful chunks._

### Understanding Semantic Similarity

Let’s use the example from the project.

The input contains two topics:

```
Generative AI
     ↓
AI-related sentences
     ↓
AI Chunk

Cricket
     ↓
Cricket-related sentences
     ↓
Cricket Chunk
```

When the sentences are converted into embeddings, sentences discussing Generative AI should be positioned closer to other AI-related sentences in the embedding space.

Similarly, Cricket-related sentences should form another semantic group.

Conceptually:

```
Embedding Space

        AI Topic
      ● S1   ● S2
          ● S3
        ● S4

                     Cricket Topic
                  ● S5   ● S6
                    ● S7
                  ● S8
```

The semantic splitter uses these relationships to determine where the topic changes.

### Semantic Breakpoints

A **breakpoint** is the point where the semantic relationship between neighboring pieces of text changes enough that they should no longer belong to the same chunk.

For example:

```
S1 → Generative AI
S2 → Language Models
S3 → AI Applications
S4 → AI in Industries
        ↓
    AI Topic
        │
        │ Semantic Breakpoint
        ↓
S5 → Cricket
S6 → Cricket Formats
S7 → Cricket Tournaments
S8 → Cricket History
        ↓
    Cricket Topic
```

The result can therefore look like:

```
Chunk 1
→ Generative AI topic

Chunk 2
→ Cricket topic
```

This is different from length-based splitting, where the boundary would primarily be determined by the configured chunk size.

### Example: `SemanticChunker`

LangChain provides `SemanticChunker` for this approach.

The project contains implementations using both **OpenAI embeddings** and **Google Generative AI embeddings**. The OpenAI version initializes `SemanticChunker` with `OpenAIEmbeddings`, while the Google version uses `GoogleGenerativeAIEmbeddings` with the `models/embedding-004` model.

To keep both provider options together, we can present the example like this:

```python
from langchain_experimental.text_splitter import SemanticChunker

# If using OpenAI
# from langchain_openai.embeddings import OpenAIEmbeddings

# If using Google Generative AI
from langchain_google_genai import GoogleGenerativeAIEmbeddings

from dotenv import load_dotenv

load_dotenv()

# If using OpenAI
# embeddings = OpenAIEmbeddings()

# If using Google Generative AI
embeddings = GoogleGenerativeAIEmbeddings(
    model="models/embedding-004"
)

text_splitter = SemanticChunker(
    embeddings,
    breakpoint_threshold_type="standard_deviation",
    breakpoint_threshold_amount=3
)

sample = """
Generative AI is transforming the way people create content. It can generate text, images, code, audio, and videos with remarkable quality. Large language models learn patterns from massive datasets and use that knowledge to produce human-like responses. Businesses use Generative AI for chatbots, content creation, software development, and customer support.

Cricket is one of the most popular sports in the world. It is played between two teams of eleven players and has formats such as Test matches, One Day Internationals, and T20s. Major tournaments like the ICC Cricket World Cup and the Indian Premier League attract millions of fans globally. Cricket is known for its rich history, strategy, and passionate fan base.
"""

docs = text_splitter.create_documents([sample])

print("Number of Chunks:", len(docs))

for i, doc in enumerate(docs, start=1):
    print(f"\nChunk {i}")
    print("-" * 50)
    print(doc.page_content)
```

The Google implementation follows the same `SemanticChunker` process, while the OpenAI project version directly passes `OpenAIEmbeddings()` to the splitter.

### Understanding the Code

First, we import `SemanticChunker`:

```python
from langchain_experimental.text_splitter import SemanticChunker
```

This is the experimental text splitter used for semantic-based chunking.

Next, we import an embedding model.

For OpenAI:

```python
from langchain_openai.embeddings import OpenAIEmbeddings
```

For Google Generative AI:

```python
from langchain_google_genai import GoogleGenerativeAIEmbeddings
```

The embedding model is important because semantic splitting requires a way to represent sentences as vectors.

We then configure the embeddings:

```
embeddings = GoogleGenerativeAIEmbeddings(
    model="models/embedding-004"
)
```

This creates the embedding model that will be used by `SemanticChunker`.

Next, we create the semantic splitter:

```
text_splitter = SemanticChunker(
    embeddings,
    breakpoint_threshold_type="standard_deviation",
    breakpoint_threshold_amount=3
)
```

Here:

- **embeddings** → provides the embedding model used to represent the text semantically.
- **breakpoint_threshold_type="standard_deviation"** → specifies the method used to determine semantic breakpoints.
- **breakpoint_threshold_amount=3** → configures the threshold used by that breakpoint method.

The project uses these same breakpoint settings in both the OpenAI and Google implementations.

We then define our sample text:

```
sample = """
Generative AI is transforming the way people create content...
...
Cricket is one of the most popular sports in the world...
...
"""
```

The sample intentionally contains two different topics:

```
Generative AI
      ↓
AI-related sentences

Cricket
      ↓
Cricket-related sentences
```

This makes it easier to see how semantic chunking can identify a change in topic.

The actual chunking happens here:

```
docs = text_splitter.create_documents([sample])
```

Unlike the earlier `split_text()` examples, `create_documents()` creates LangChain `Document` objects from the resulting semantic chunks.

Finally, we print the number of chunks and their contents:

```python
print("Number of Chunks:", len(docs))

for i, doc in enumerate(docs, start=1):
    print(f"\nChunk {i}")
    print("-" * 50)
    print(doc.page_content)
```

The project Google implementation uses this same loop to display every generated chunk.

### Output

The program first displays the number of chunks:

```
Number of Chunks: <number of chunks>
```

It then prints each chunk separately:

```
Chunk 1
--------------------------------------------------
Generative AI is transforming the way people create content...
...
```

```
Chunk 2
--------------------------------------------------
Cricket is one of the most popular sports in the world...
...
```

The exact number and boundaries of semantic chunks are determined by the embedding model and the configured breakpoint threshold.

Conceptually, for this example, we expect the sentences to be grouped around their two major topics:

```
Chunk 1 → Generative AI topic
Chunk 2 → Cricket topic
```

The project code prints the actual generated chunks at runtime rather than hard-coding their contents.

### How the Code Executes

Let’s follow the complete execution step by step.

**1. Load environment variables**

```
load_dotenv()
```

This loads environment variables required by the selected embedding provider.

**2. Initialize the embedding model**

The selected embedding model is created.

Conceptually:

```
Sentence
   ↓
Embedding Model
   ↓
Vector Representation
```

**3. Initialize**`SemanticChunker`

```
text_splitter = SemanticChunker(
    embeddings,
    breakpoint_threshold_type="standard_deviation",
    breakpoint_threshold_amount=3
)
```

The embedding model and breakpoint configuration are passed to the semantic splitter.

**4. Provide the input text**

The sample contains sentences about Generative AI followed by sentences about Cricket.

**5. Create document chunks**

```
docs = text_splitter.create_documents([sample])
```

The semantic splitter processes the text and determines where meaningful semantic boundaries occur.

Conceptually:

```
Input Text
     ↓
Sentences
     ↓
Embeddings
     ↓
Semantic Similarity
     ↓
Breakpoints
     ↓
Semantic Groups
     ↓
Document Chunks
```

**6. Display the chunks**

The program loops through the generated `Document` objects and prints their contents.

### Complete Flow

The complete semantic splitting process can be represented as:

```
Input Text
     ↓
Split into Sentences
     ↓
Embedding Model
     ↓
Convert Sentences into Vectors
     ↓
Compare Semantic Similarity
     ↓
Identify Semantic Breakpoints
     ↓
Group Related Sentences
     ↓
Create Document Chunks
     ↓
Print Chunks
```

For our example:

```
Generative AI Sentences
          ↓
     Embeddings
          ↓
  Semantic Similarity
          ↓
     AI Topic Chunk

Cricket Sentences
          ↓
     Embeddings
          ↓
  Semantic Similarity
          ↓
   Cricket Topic Chunk
```

### Comparing All Four Text Splitting Approaches

At this point, we’ve covered four different ways to create chunks:

```
1. Length-Based
        ↓
Fixed Length

2. Text-Structured
        ↓
General Text Structure
        ↓
Recursive Splitting

3. Document-Structured
        ↓
Document-Specific Structure
        ↓
Language-Specific Separators

4. Semantic Meaning Based
        ↓
Semantic Similarity
        ↓
Meaningful Topic Boundaries
```

Each approach answers a slightly different question:

- Length-Based: How much text should go into each chunk?
- Text-Structured: How can we preserve the natural structure of general text?
- Document-Structured: How can we preserve the structure of a specific document format?
- Semantic Meaning Based: Where does the meaning or topic of the text change?

> **Semantic meaning based text splitters use embeddings and semantic similarity to identify meaningful boundaries in text, allowing related sentences to be grouped together even when those groups are not defined by a fixed length or document structure.**

With this, we’ve covered all four major text-splitting strategies in this part: **Length-Based, Text-Structured, Document-Structured, and Semantic Meaning Based**.

## Key Takeaways

- Text splitting breaks large documents into smaller, manageable chunks that can be used effectively in downstream AI applications.
- Length-Based Text Splitters divide text using a fixed size, with chunk_size controlling the amount of text in each chunk and chunk_overlap controlling the shared context between consecutive chunks.
- Text-Structured Text Splitters use RecursiveCharacterTextSplitter to recursively preserve the natural structure of general text while creating chunks.
- Document-Structured Text Splitters use language-specific separators to work with structured formats such as Markdown and Python code.
- Semantic Meaning Based Text Splitters use embeddings and semantic similarity to identify meaningful boundaries and group related content together.
- Larger **chunk_size** generally allows more content to stay together, resulting in fewer and larger chunks.
- Smaller **chunk_size** produces smaller chunks and may require the splitter to move toward finer structural levels.
- Different documents require different splitting strategies, and choosing an appropriate strategy can help preserve useful context for downstream processing.

## Conclusion

Text splitting is an important step when working with large documents in LangChain. Instead of passing an entire document directly to an LLM or embedding model, we can divide it into smaller chunks that are easier to process and retrieve.

In this part, we explored four different approaches:

- Length-Based Text Splitters — split text according to a fixed size using parameters such as chunk_size and chunk_overlap.
- Text-Structured Text Splitters — use RecursiveCharacterTextSplitter to preserve the natural structure of general text.
- Document-Structured Text Splitters — use language-specific separators to work with structured formats such as Markdown and Python code.
- Semantic Meaning Based Text Splitters — use embeddings and semantic similarity to group related content based on meaning.

The key lesson is that **there is no single splitting strategy that works perfectly for every type of document**. The right approach depends on the structure and nature of the content we are working with.

Once documents have been split into meaningful chunks, they are ready for the next stages of an AI application, such as **embedding, vector storage, retrieval, and RAG**.

In the next part, we’ll continue building on this foundation and explore how these chunks can be used in the **document processing and retrieval pipeline**.

### What’s Next?

Now that we understand how to split large documents into meaningful chunks, the next question is:

> **Where do we store these chunks, and how do we retrieve the most relevant ones when a user asks a question?**

This leads us to **Vector Stores in LangChain**.

In the next part, we’ll learn:

- What is a Vector Store? — how embeddings and their associated metadata are stored and retrieved.
- Vector Store vs. Vector Database — understanding the difference between a lightweight vector store and a full-fledged vector database.
- Vector Stores in LangChain — how LangChain provides a common interface across different vector-store backends.
- Similarity Search — how we retrieve documents that are most similar to a query.
- Metadata Filtering — how metadata can be used to narrow down retrieval results.
- CRUD Operations — how to add, view, update, and delete documents from a vector store.
- Chroma Vector Store — how to use Chroma as a lightweight, open-source vector database for local development and small-to-medium-scale applications.

We’ll also work through a practical Chroma example where we create LangChain `Document` objects, add them to a vector store, perform similarity searches, filter by metadata, and manage the stored documents.

The overall journey will now look like:

```
Documents
    ↓
Document Loaders
    ↓
Text Splitters
    ↓
Chunks
    ↓
Embeddings
    ↓
Vector Store
    ↓
Similarity Search
    ↓
Relevant Documents
```

This is an important step toward understanding how **Retrieval-Augmented Generation (RAG)** systems find the right information before sending it to an LLM.

In Part 12, we’ll move from creating useful chunks to storing and retrieving them using Vector Stores in LangChain.

> **Series:**Generative AI usingLangChain — Part 11 of 18

## Connect with me

**_Connect with me on_**[**_LinkedIn_**](https://www.linkedin.com/in/shubhamnagar234/)**_,_**[**_GitHub_**](https://github.com/shubhamnagar234)**_,_**[**_X (Twitter)_**](https://x.com/nagarshubham234)**_, or explore my_**[**_Portfolio_**](https://shubhamnagar234.vercel.app/)**_._**
