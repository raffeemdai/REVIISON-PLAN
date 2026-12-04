---
title: "Structured Output in LangChain: TypedDict, Pydantic, and JSON Schema — Part 5"
author: Shubham Nagar
author_url: "https://medium.com/@shubhamnagar234"
published: 2026-09-20
source: Medium
source_url: "https://medium.com/@shubhamnagar234/structured-output-in-langchain-typeddict-pydantic-and-json-schema-part-5-8e4cdcb032c4"
reading_time: 25 min read
---

# Structured Output in LangChain: TypedDict, Pydantic, and JSON Schema — Part 5

> A beginner-friendly guide to structured outputs, `with_structured_output()`, TypedDict, Pydantic, and JSON Schema in LangChain.

Language models are very good at generating human-readable text.

But when we build real-world AI applications, simply getting a block of text is often not enough.

For example, suppose we ask an LLM to analyze a product review. We may want the response to contain specific fields such as:

- Summary
- Sentiment
- Key themes
- Pros
- Cons
- Reviewer name

If the model returns these as free-form text, our application has to manually interpret and extract the information.

Instead, we can ask the model to return the response in a **well-defined structure**.

> This is where **Structured Output** becomes useful.

In LangChain, structured output allows us to define the structure we expect from the model and work with the resulting data more reliably.

> Imagine you have thousands of product reviews.
>
> You want to automatically extract the **summary, sentiment, key themes, pros, and cons** from every review.
>
> You send a review to an LLM and get back a beautifully written paragraph.
>
> It sounds useful — until your application needs to extract the sentiment, store the pros in a database, or send the result through an API.
>
> Now you have a problem.
>
> **How do we make the model return information in a predictable structure that our application can actually work with?**
>
> This is where **Structured Output** comes in.

## Overview

- _What is Structured Output?_
- _Why do we need Structured Output?_
- _Ways to get Structured Output_
- **_with_structured_output()_**
- _Structured Output with Hugging Face_
- _TypedDict_
- _Pydantic_
- _JSON Schema_
- _When to use TypedDict, Pydantic, or JSON Schema_
- _A Few Things to Remember!_
- _Key Takeaways_
- _Conclusion_
- _What’s Next?_

## What is Structured Output?

In LangChain, **Structured Output** refers to having a language model return its response in a **well-defined data format**, such as JSON, instead of returning only free-form text.

This makes the model’s output easier to **parse and work with programmatically**.

For example, suppose we ask an LLM:

```
Can you create a one-day travel itinerary for Paris?
```

The model might return a natural-language response like:

```
Morning: Visit the Eiffel Tower.
Afternoon: Walk through the Louvre Museum.
Evening: Enjoy dinner at a Seine riverside café.
```

This response is useful for a human, but an application would have to manually extract the time and activity from the text.

With structured output, we can instead ask the model to return the same information in a predefined structure:

```
[
  {
    "time": "Morning",
    "activity": "Visit the Eiffel Tower"
  },
  {
    "time": "Afternoon",
    "activity": "Walk through the Louvre Museum"
  },
  {
    "time": "Evening",
    "activity": "Enjoy dinner at a Seine riverside café"
  }
]
```

and so on for the other activities.

Now the application can directly access fields such as `time` and `activity` without manually parsing the generated text.

![A diagram showing a Paris travel itinerary prompt producing an unstructured language-model response and then a structured JSON output containing time and activity fields.](https://miro.medium.com/v2/1*JYA-Pke1HCdUcrrRHYMrMA.png)

_Structured output converts a free-form travel itinerary into a predictable JSON structure._

The progression should be:

> **Paris itinerary → unstructured response → structured JSON →**`with_structured_output()`**→ TypedDict / Pydantic / JSON Schema.**
>
> **Structured Output makes AI responses predictable and machine-readable, allowing applications to work with model-generated information more reliably.**

## Why Do We Need Structured Output?

Language models are very good at generating natural-language responses, but real-world applications often need information in a **specific and predictable format**.

Consider an application that analyzes products from **Amazon**.

Suppose we have information about many products:

```
Products
   ↓
Product 1
Product 2
Product 3
   ...
Product N
```

An LLM can analyze this information and extract useful insights such as:

- Topic — The main subjects discussed.
- Pros — Positive aspects of the product.
- Cons — Negative aspects of the product.
- Sentiment — A numerical representation of the overall sentiment.

The problem is that if the model returns these insights as ordinary text, our application would have to manually parse the response before it could use the information.

Instead, we can ask the model to return the information in a predefined structure:

```
topic      → [ ... ]
pros       → [ ... ]
cons       → [ ... ]
sentiment  → 0.5
```

Now the structured information can be passed directly to another component of the application, such as an **API**.

The overall workflow becomes:

```
Amazon
   ↓
Products
   ↓
LLM
   ↓
Structured Output
   ↓
API
```

This is particularly important when building applications where AI-generated information needs to be consumed by other software components.

### Common Use Cases

The project highlights three important use cases for structured output: **Data Extraction, API Building, and Agents**.

- Data Extraction — Extract specific information from unstructured text into predefined fields.
- API Building — Return predictable data that can be consumed by other applications.
- AI Agents — Provide structured information that can be passed between different components of an agent workflow.

For example, instead of an application receiving:

```
The product has several positive features,
but there are also some disadvantages.
Overall, the sentiment is moderate.
```

it can receive:

```json
{
  "topic": ["..."],
  "pros": ["..."],
  "cons": ["..."],
  "sentiment": 0.5
}
```

The application can then access each field directly without manually interpreting the generated text.

### Benefits of Structured Output

Structured output provides several important benefits:

- Consistent Format — The response follows a predictable structure such as JSON, a list, or a defined schema.
- Easy to Process Programmatically — Applications can directly access fields such as topic, pros, cons, and sentiment.
- Better Reliability for Automation — Structured information is easier to store, validate, search, and connect with APIs or databases.

This makes structured output especially valuable when the output of an LLM is **not the final answer for a human**, but instead becomes **input for another part of a software system**.

So the difference can be summarized as:

```
Unstructured Output

Prompt
  ↓
LLM
  ↓
Free-form Text
  ↓
Manual Parsing
  ↓
Application
```

With structured output:

```
Structured Output

Prompt
  ↓
LLM
  ↓
Predefined Structure
  ↓
Machine-readable Data
  ↓
Application
```

![A diagram showing Amazon products being processed into structured fields such as topic, pros, cons, and sentiment before being sent to an API.](https://miro.medium.com/v2/1*koGFIm-ybCUzoUh96ZLUaw.png)

_Structured output transforms product information into predictable fields that can be consumed by an API._

> **Structured output allows AI-generated information to move reliably from an LLM into applications, APIs, databases, and other automated workflows.**

## Ways to Get Structured Output

There are different ways to get structured responses from a language model in LangChain.

The approach we use depends on whether the **LLM or chat model supports native structured output**.

At a high level, there are two approaches:

```
LLMs
  ↓
 ┌──────────────────────────────┐
 │                              │
with_structured_output()    Output Parsers
 │                              │
 └──────────────────────────────┘
```

### 1. Using `with_structured_output()`

If the model supports structured output, LangChain provides the `with_structured_output()` method.

It allows us to specify the structure we want the model to return.

Conceptually, the workflow is:

```
LLM
  ↓
with_structured_output()
  ↓
Defined Structure
  ↓
Structured Response
```

This is the approach we will primarily explore in this part using different schema definitions such as:

- TypedDict
- Pydantic
- JSON Schema

The advantage is that LangChain can handle the structured-output interaction with the model instead of requiring us to manually parse the generated text.

### 2. Using Output Parsers

Not every model supports native structured output.

When a model cannot directly provide structured output, we can use **Output Parsers** to convert the model’s response into the required structure.

The workflow becomes:

```
LLM
  ↓
Output Parser
  ↓
Structured Output
```

Output parsers act as an additional processing step between the model’s response and our application.

We will explore **Output Parsers in more detail in Part 6** of this series.

### Which Approach Should We Use?

The choice depends mainly on the capabilities of the model we are working with.

- Model supports structured output → Use with_structured_output().
- Model does not support structured output → Use an appropriate output parser.

This gives us two paths for working with structured responses:

![A diagram showing LLMs branching into with_structured_output for models that support structured output and output parsers for models that do not.](https://miro.medium.com/v2/1*bvRQ9bfhyK5IOO_WEEtT7w.png)

_Two approaches for obtaining structured output from language models in LangChain._

> **When a model supports native structured output,**`with_structured_output()`**provides a convenient way to define and receive structured responses; otherwise, output parsers can be used as an alternative.**

## `with_structured_output()`

LangChain provides the `with_structured_output()` method to make it easier to get structured responses from a language model.

Instead of asking the model to return free-form text and then manually parsing that response, we can define the **structure we expect** and pass that structure to the model.

The basic idea is:

```
LLM
 ↓
with_structured_output()
 ↓
Data Format
 ↓
Structured Response
```

The `with_structured_output()` method can work with different ways of defining the expected structure, including:

- TypedDict
- Pydantic
- JSON Schema

These approaches allow us to describe what fields the model should return and, depending on the schema type, provide additional validation or type information.

![A diagram showing an LLM connected to with_structured_output(), which accepts a data format and can produce structured output using TypedDict, Pydantic, or JSON Schema.](https://miro.medium.com/v2/1*Et5kZHfk959oWTkGfJfe0A.png)

_The `with\_structured\_output()` method connects an LLM with a predefined data format such as TypedDict, Pydantic, or JSON Schema._

### How `with_structured_output()` Works

The method is used by calling it on a model and passing the schema we want to use:

```
structured_model = model.with_structured_output(Review)
```

Here, `Review` represents the structure we want the model to follow.

We can then invoke the structured model just like a normal model:

```
result = structured_model.invoke(
    "Product review text goes here..."
)
```

Instead of receiving only a block of generated text, the result follows the structure defined by `Review`.

The project demonstrates this approach using a product review and a `Review` schema containing fields such as `key_themes`, `summary`, `sentiment`, `pros`, `cons`, and `name`.

### Example

Let’s look at the overall flow used in the project:

```
Product Review
      ↓
     LLM
      ↓
with_structured_output()
      ↓
     Review
      ↓
Structured Response
```

For example, the model receives a review of the **Samsung Galaxy S24 Ultra** and is asked to extract information such as key themes, summary, sentiment, pros, cons, and reviewer name.

![A diagram showing product reviews being passed to an LLM and transformed into structured fields such as summary and sentiment.](https://miro.medium.com/v2/1*b3MzGRITseo-hCa-vSd-vQ.png)

_A product review can be transformed into structured fields using `with\_structured\_output()`._

The important idea is that the **schema defines the shape of the response**, while `with_structured_output()` connects that schema to the model.

In the next sections, we’ll look at the three schema approaches used in the project:

1. TypedDict
2. Pydantic
3. JSON Schema

> `with_structured_output()`**allows us to define the expected structure of an LLM response and receive machine-readable data instead of relying on free-form text parsing.**

## Structured Output with Hugging Face

o far, we used `ChatOpenAI` to generate structured output. However, the same `with_structured_output()` approach can also be used with other supported model integrations.

For example, the project demonstrates structured output with a **Hugging Face model** using `ChatHuggingFace` and `HuggingFaceEndpoint`.

The implementation uses the `TinyLlama/TinyLlama-1.1B-Chat-v1.0` model:

```python
from dotenv import load_dotenv
from typing import Optional, Literal
from pydantic import BaseModel, Field
from langchain_huggingface import ChatHuggingFace, HuggingFaceEndpoint

load_dotenv()

llm = HuggingFaceEndpoint(
    repo_id="TinyLlama/TinyLlama-1.1B-Chat-v1.0",
    task="text-generation"
)

model = ChatHuggingFace(llm=llm)

# schema
class Review(BaseModel):

    key_themes: list[str] = Field(
        description="Write down all the key themes discussed in the review in a list"
    )

    summary: str = Field(
        description="A brief summary of the review"
    )

    sentiment: Literal["pos", "neg"] = Field(
        description="Return sentiment of the review either negative, positive or neutral"
    )

    pros: Optional[list[str]] = Field(
        default=None,
        description="Write down all the pros inside a list"
    )

    cons: Optional[list[str]] = Field(
        default=None,
        description="Write down all the cons inside a list"
    )

    name: Optional[str] = Field(
        default=None,
        description="Write the name of the reviewer"
    )

structured_model = model.with_structured_output(Review)

result = structured_model.invoke(
    """I recently upgraded to the Samsung Galaxy S24 Ultra, and I must say, it’s an absolute powerhouse! The Snapdragon 8 Gen 3 processor makes everything lightning fast—whether I’m gaming, multitasking, or editing photos. The 5000mAh battery easily lasts a full day even with heavy use, and the 45W fast charging is a lifesaver.

The S-Pen integration is a great touch for note-taking and quick sketches, though I don't use it often. What really blew me away is the 200MP camera—the night mode is stunning, capturing crisp, vibrant images even in low light. Zooming up to 100x actually works well for distant objects, but anything beyond 30x loses quality.

However, the weight and size make it a bit uncomfortable for one-handed use. Also, Samsung’s One UI still comes with bloatware—why do I need five different Samsung apps for things Google already provides? The $1,300 price tag is also a hard pill to swallow.

Pros:
Insanely powerful processor (great for gaming and productivity)
Stunning 200MP camera with incredible zoom capabilities
Long battery life with fast charging
S-Pen support is unique and useful

Review by Alice
"""
)

print(result)
```

This example follows the same basic process:

```
Hugging Face Model
       ↓
Pydantic Schema
       ↓
with_structured_output()
       ↓
Structured Result
```

The important point is that the **schema definition remains separate from the model provider**. Here, we use a Pydantic `Review` model while the underlying model is served through Hugging Face.

## TypedDict

**TypedDict** is a way to define a dictionary in Python where you specify the **keys and value types** that the dictionary should contain.

In structured output, TypedDict can be used to describe the expected structure of the response without creating a full Python class with runtime validation.

### Why Use TypedDict?

TypedDict is useful when we want to give Python information about the **expected structure and types** of our data.

- Defines the expected keys — Specifies which fields should exist in the structured output.
- Defines value types — Specifies the expected type of each field, such as str, int, or list[str].
- Provides type hints — Helps with better coding, editor support, and understanding the expected data structure.
- Lightweight — It provides structure without adding runtime data validation.

One important thing to remember is that **TypedDict does not validate the data at runtime**. It primarily provides type hints and describes the expected structure.

For example, a simple TypedDict can define a `Person` structure:

```python
from typing import TypedDict

class Person(TypedDict):
    name: str
    age: int

new_person: Person = {
    "name": "Alice",
    "age": "30"
}

print(new_person)
```

Here, we are telling Python that a `Person` should contain:

- name → a string
- age → an integer

The example in the project demonstrates this basic TypedDict structure.

However, because TypedDict does **not** perform runtime validation, the example can still contain `"30"` as a string even though `age` is defined as `int`.

### TypedDict in Structured Output

For LangChain structured output, TypedDict can also be combined with `Annotated`, `Optional`, and `Literal` to describe a more detailed schema.

In the project, we define a `Review` schema using `TypedDict`. It describes the information we want to extract from a product review, including `key_themes`, `summary`, `sentiment`, `pros`, `cons`, and `name`.

Now let’s see how we can use `TypedDict` with LangChain’s `with_structured_output()` method.

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv
from typing import TypedDict, Annotated, Optional, Literal

load_dotenv()

model = ChatOpenAI()

class Review(TypedDict):

    key_themes: Annotated[
        list[str],
        "Write down all the key themes discussed in the review in a list"
    ]

    summary: Annotated[
        str,
        "A brief summary of the review"
    ]

    sentiment: Annotated[
        Literal["pos", "neg"],
        "Return sentiment of the review either negative, positive or neutral"
    ]

    pros: Annotated[
        Optional[list[str]],
        "Write down all the pros inside a list"
    ]

    cons: Annotated[
        Optional[list[str]],
        "Write down all the cons inside a list"
    ]

    name: Annotated[
        Optional[str],
        "Write the name of the reviewer"
    ]

structured_model = model.with_structured_output(Review)
```

Here, `Review` defines the structure we expect from the model.

The schema contains:

- **key_themes** → A list of important themes from the review.
- **summary** → A short summary of the review.
- **sentiment** → The sentiment of the review.
- **pros** → A list of positive aspects.
- **cons** → A list of negative aspects.
- **name** → The name of the reviewer.

We then pass this schema to `with_structured_output()`:

```
structured_model = model.with_structured_output(Review)
```

This tells LangChain that we want the model’s response to follow the structure defined by `Review`.

The project then invokes this structured model with a Samsung Galaxy S24 Ultra review.

```python
result = structured_model.invoke(
    """I recently upgraded to the Samsung Galaxy S24 Ultra...
    
    Review by Alice
    """
)

print(result["name"])
```

The result can then be accessed using the defined field names:

```python
print(result["name"])
```

In this example, the model extracts the reviewer’s name and makes it available through the `name` field.

### Output

```
Alice
```

The code prints `result["name"]`, which accesses the `name` field directly from the structured response.

The important part is that the model’s response follows the structure defined by the `Review` TypedDict. Instead of receiving a block of free-form text, we can access individual fields such as `name`, `summary`, `sentiment`, `pros`, and `cons`.

> **Note: The exact values generated by the LLM may vary between runs. What matters here is that the response follows the structure we defined.**

So the overall process is:

```
Product Review
      ↓
TypedDict Schema
      ↓
with_structured_output()
      ↓
Structured Response
      ↓
Access Fields
```

We can think of the progression like this:

```
Simple TypedDict
      ↓
Define Keys + Types
      ↓
Add Annotated Descriptions
      ↓
Add Optional Fields
      ↓
Add Literal Values
      ↓
More Detailed Structured Output
```

So, **TypedDict is a good choice when we mainly need a lightweight structure and type hints, without requiring runtime validation.**

> **TypedDict provides a lightweight way to describe the expected structure and types of structured output, but it does not provide runtime data validation.**

## Pydantic

**Pydantic** is a data validation and data parsing library for Python. It allows us to define the expected structure of our data and validate the values against that structure.

Compared with `TypedDict`, Pydantic provides more than type hints. It can perform **runtime validation**, convert compatible input values to the expected types, and provide useful validation errors when the data does not meet the defined requirements.

For structured output, this makes Pydantic particularly useful when we want our model output to follow a well-defined schema.

### Basic Example

Let’s start with a simple Pydantic model:

```python
from pydantic import BaseModel

class Student(BaseModel):
    name: str
    age: int

student = Student(
    name="Alice",
    age=30
)

print(student)
```

Here, `Student` defines the structure of our data:

- **name** → must be a string.
- **age** → must be an integer.

When we create a `Student` object, Pydantic checks the provided data against these definitions.

### Default Values

Pydantic allows us to provide default values for fields.

The project demonstrates this with:

```java
class Student(BaseModel):
    name: str = "Alice"
```

If a value for `name` is not provided, Pydantic uses `"Alice"` as the default value.

### Optional Fields

We can also define fields that may or may not be provided.

The project uses:

```
age: Optional[int] = None
```

This means `age` can contain an integer or `None`.

Similarly, a field can be made optional when defining a structured output schema.

### Type Coercion

One useful feature of Pydantic is that it can convert compatible input values to the expected type.

For example, the project provides the age as a string:

```
new_student = {
    "age": "30",
    "email": "abc@gmail.com"
}

student = Student(**new_student)
```

Even though `"30"` is provided as a string, the `age` field is defined as `Optional[int]`. Pydantic converts the compatible value so that the resulting `age` is an integer.

This is an important difference from simply describing the expected type with type hints.

### Built-in Validation

Pydantic also supports validation for fields that have specific requirements.

For example, the project uses `EmailStr`:

```
email: EmailStr
```

This tells Pydantic that the value should be a valid email address.

If the provided value does not satisfy the expected format, Pydantic can raise a validation error.

### The `Field()` Function

Pydantic’s `Field()` function allows us to provide additional information and constraints for a field.

The project uses:

```
cgpa: float = Field(
    gt=0,
    lt=10,
    default=5,
    description="A decimal value representing the cgpa of the student",
)
```

Here, `Field()` defines several properties:

- **gt=0** → value must be greater than 0.
- **lt=10** → value must be less than 10.
- **default=5** → default value is 5.
- **description** → describes what the field represents.

The same `Field()` concept is also useful when defining structured output schemas because the descriptions can communicate what information should be returned for each field.

### Complete Example

Let’s look at the complete example from the project:

```python
from pydantic import BaseModel, EmailStr, Field
from typing import Optional

class Student(BaseModel):

    name: str = "Alice"
    age: Optional[int] = None
    email: EmailStr
    cgpa: float = Field(
        gt=0,
        lt=10,
        default=5,
        description="A decimal value representing the cgpa of the student",
    )

new_student = {"age": "30", "email": "abc@gmail.com"}

student = Student(**new_student)

student_dict = dict(student)

print(student_dict["age"])

student_json = student.model_dump_json()
```

This is the implementation provided in the project.

The resulting dictionary contains the parsed student information, including the default values:

```json
{
    "name": "Alice",
    "age": 30,
    "email": "abc@gmail.com",
    "cgpa": 5.0
}
```

The project then demonstrates two useful ways to work with the Pydantic object:

```
student_dict = dict(student)
```

This converts the Pydantic object into a dictionary.

And:

```
student_json = student.model_dump_json()
```

This converts the Pydantic object into a JSON representation.

### Pydantic with `with_structured_output()`

Now that we understand how Pydantic defines and validates structured data, let’s use it with LangChain’s `with_structured_output()` method.

In the project, we define a `Review` model using Pydantic. This model describes the structure we want the LLM to return:

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv
from typing import Optional, Literal
from pydantic import BaseModel, Field

load_dotenv()

model = ChatOpenAI()

class Review(BaseModel):

    key_themes: list[str] = Field(
        description="Write down all the key themes discussed in the review in a list"
    )

    summary: str = Field(
        description="A brief summary of the review"
    )

    sentiment: Literal["pos", "neg"] = Field(
        description="Return sentiment of the review either negative, positive or neutral"
    )

    pros: Optional[list[str]] = Field(
        default=None,
        description="Write down all the pros inside a list"
    )

    cons: Optional[list[str]] = Field(
        default=None,
        description="Write down all the cons inside a list"
    )

    name: Optional[str] = Field(
        default=None,
        description="Write the name of the reviewer"
    )
```

Here, each field describes a piece of information we want to extract from the product review:

- **key_themes** → A list of important themes discussed in the review.
- **summary** → A brief summary of the review.
- **sentiment** → The sentiment value, restricted to the defined Literal values.
- **pros** → A list of positive aspects, if available.
- **cons** → A list of negative aspects, if available.
- **name** → The reviewer's name, if available.

We then pass the Pydantic model to `with_structured_output()`:

```
structured_model = model.with_structured_output(Review)
```

Now the model knows the structure it should follow when generating its response. The project then invokes this structured model with the Samsung Galaxy S24 Ultra review:

```python
result = structured_model.invoke(
    """I recently upgraded to the Samsung Galaxy S24 Ultra...
    
    Review by Alice
    """
)

print(result)
```

The complete implementation follows the same pattern we saw with TypedDict:

```
Define the schema
      ↓
Pass it to with_structured_output()
      ↓
Invoke the model
      ↓
Receive structured data
```

The important difference is that here the schema is a **Pydantic model**, so the returned result is represented using the Pydantic structure rather than simply relying on Python type hints.

### Output

An example structured response can look like this:

```
key_themes=['Performance', 'Camera', 'Battery', 'S-Pen']
summary='The reviewer is highly impressed with the Samsung Galaxy S24 Ultra.'
sentiment='pos'
pros=['Powerful processor', 'Excellent camera', 'Long battery life']
cons=['Heavy', 'Expensive']
name='Alice'
```

The exact values generated by the LLM may vary between runs. What matters is that the response follows the structure defined by the `Review` Pydantic model.

Instead of receiving a block of free-form text, we get clearly defined fields that we can work with programmatically.

For example, the result can be accessed through the fields defined by the Pydantic model.

This gives us a practical way to combine **Pydantic’s validation and schema capabilities** with LangChain’s `with_structured_output()` method.

The overall flow is:

```
Pydantic Schema
      ↓
with_structured_output()
      ↓
      LLM
      ↓
Structured Pydantic Object
      ↓
dict / JSON
```

So Pydantic gives us both a **defined structure** and **runtime validation**, making it a powerful option when working with structured output.

> **Pydantic allows us to define structured data with types, defaults, constraints, and validation, and then work with the validated result as a Python object, dictionary, or JSON.**

## JSON Schema

**JSON Schema** is a standard vocabulary used to describe and validate the structure of JSON data.

It provides a **language-agnostic** way to define the exact structure, data types, and constraints we expect from a model’s output. Unlike Pydantic, JSON Schema can be defined directly using standard Python dictionaries and does not require a third-party validation library such as Pydantic.

## Why Use JSON Schema?

JSON Schema is useful when we want to define a structured output format using a standard JSON-based representation.

It allows us to:

- Define the structure — Specify whether the expected output is an object, array, string, number, and so on.
- Define types — Specify the expected data type for each field.
- Define arrays and nested objects — Build more complex output structures.
- Specify enums — Restrict a field to a predefined set of values.
- Add descriptions — Explain what each field should contain.
- Define required fields — Specify which fields must be present.
- Remain language-independent — The schema can be understood across different programming languages and systems.

### Basic JSON Schema

A JSON Schema can be represented using a standard Python dictionary:

```
json_schema = {
    "title": "student",
    "description": "schema about students",
    "type": "object",
    "properties": {
        "name": {
            "type": "string"
        },
        "age": {
            "type": "integer"
        }
    },
    "required": ["name"]
}
```

Here, we define a `student` object with two properties:

- **name** → must be a string.
- **age** → must be an integer.
- **name** → is required.

The `age` field is not included in the `required` list, so it is optional.

> **JSON Schema provides a standard, language-independent way to define the structure, types, and constraints of structured data.**

### JSON Schema with `with_structured_output()`

Now let’s see how we can use a JSON Schema with LangChain’s `with_structured_output()` method.

In the project, the expected structure is defined using a standard Python dictionary:

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

load_dotenv()

model = ChatOpenAI()

json_schema = {
    "title": "Review",
    "type": "object",
    "properties": {
        "key_themes": {
            "type": "array",
            "items": {"type": "string"},
            "description": "Write down all the key themes discussed in the review in a list",
        },
        "summary": {
            "type": "string",
            "description": "A brief summary of the review"
        },
        "sentiment": {
            "type": "string",
            "enum": ["pos", "neg"],
            "description": "Return sentiment of the review either negative, positive or neutral",
        },
        "pros": {
            "type": ["array", "null"],
            "items": {"type": "string"},
            "description": "Write down all the pros inside a list",
        },
        "cons": {
            "type": ["array", "null"],
            "items": {"type": "string"},
            "description": "Write down all the cons inside a list",
        },
        "name": {
            "type": ["string", "null"],
            "description": "Write the name of the reviewer",
        },
    },
    "required": ["key_themes", "summary", "sentiment"],
}
```

This schema defines a `Review` object with fields for:

- **key_themes** → A list of important themes from the review.
- **summary** → A brief summary of the review.
- **sentiment** → A value restricted to the defined options.
- **pros** → A list of positive aspects or null.
- **cons** → A list of negative aspects or null.
- **name** → The reviewer's name or null.

The `required` field specifies which fields must be present in the structured response. In this example, `key_themes`, `summary`, and `sentiment` are required.

We then pass this JSON Schema directly to `with_structured_output()`:

```
structured_model = model.with_structured_output(json_schema)
```

The model can now use the schema to produce a structured response.

We then invoke the structured model with the same Samsung Galaxy S24 Ultra review:

```python
result = structured_model.invoke(
    """I recently upgraded to the Samsung Galaxy S24 Ultra...

    Review by Alice
    """
)

print(result)
```

The complete implementation follows the same pattern we saw with TypedDict and Pydantic:

```
JSON Schema
      ↓
with_structured_output()
      ↓
      LLM
      ↓
Structured Result
```

The important difference is that **JSON Schema defines the expected structure using a standard JSON-based dictionary**, rather than a Python `TypedDict` or Pydantic class.

### Output

An example structured response can look like this:

```
{
    'key_themes': [
        'Performance',
        'Camera',
        'Battery',
        'S-Pen'
    ],
    'summary': 'The reviewer is highly impressed with the Samsung Galaxy S24 Ultra.',
    'sentiment': 'pos',
    'pros': [
        'Powerful processor',
        'Excellent camera',
        'Long battery life'
    ],
    'cons': [
        'Heavy',
        'Expensive'
    ],
    'name': 'Alice'
}
```

The exact values generated by the LLM may vary between runs. What matters is that the response follows the structure defined by the JSON Schema.

Unlike the Pydantic example, we do not need to create a Python class to define the schema. Instead, we describe the expected structure using a standard dictionary and pass it directly to `with_structured_output()`.

This gives us a structured result that can be processed programmatically while keeping the schema in a **standard, language-independent format**.

This makes it useful when you want a structured format that can be shared across **different APIs, systems, or programming languages**.

### JSON Schema vs Pydantic

The main difference is how we define and work with the schema:

- Pydantic → Define the schema using Python classes and get features such as runtime validation, defaults, and automatic type conversion.
- JSON Schema → Define the schema using a standard JSON-based structure without requiring Pydantic.

The project recommends JSON Schema when we want **validation without Python-specific objects** or when we want a **standard format that can be shared across APIs, systems, or programming languages**.

> **JSON Schema allows us to define structured model output using a standard, language-independent format with explicit types, constraints, descriptions, and required fields.**

## When to Use TypedDict, Pydantic, or JSON Schema

We have now seen three different ways to define the structure of model output:

- TypedDict
- Pydantic
- JSON Schema

Each approach has a different purpose. The choice depends on whether we need simple type hints, runtime validation, automatic conversion, or a language-independent format.

### Use TypedDict If

Choose **TypedDict** when you mainly need a lightweight structure and type hints.

- You only need type hints — You want to describe the basic structure of the expected output.
- You don’t need validation — You don’t need to validate constraints such as whether a number is positive.
- You trust the LLM to return correct data — You don’t require additional runtime validation.

### Use Pydantic If

Choose **Pydantic** when you need stronger validation and data handling.

- You need data validation — For example, restricting a sentiment field to specific values.
- You need default values — Useful when a field might be missing from the model’s response.
- You want automatic type conversion — For example, converting "100" into 100.

### Use JSON Schema If

Choose **JSON Schema** when you want to define the structure using a standard JSON format.

- You don’t want to import an additional Python library such as Pydantic.
- You need validation but don’t need Python objects.
- You want to define a structure in a standard JSON format.

### Comparing the Three Approaches

Since **Medium doesn’t support Markdown tables**, we can compare them using a simple list:

**TypedDict**

- Basic structure: Yes
- Type enforcement: Yes
- Data validation: No
- Default values: No
- Automatic conversion: No
- Cross-language compatibility: No

**Pydantic**

- Basic structure: Yes
- Type enforcement: Yes
- Data validation: Yes
- Default values: Yes
- Automatic conversion: Yes
- Cross-language compatibility: No

**JSON Schema**

- Basic structure: Yes
- Type enforcement: Yes
- Data validation: Yes
- Default values: No
- Automatic conversion: No
- Cross-language compatibility: Yes

### Quick Guide

A simple way to remember the differences is:

- TypedDict → Use for lightweight structured outputs with simple typing.
- Pydantic → Use when you need validation, defaults, and automatic parsing.
- JSON Schema → Use when sharing structured formats across APIs, systems, or multiple programming languages.

> **Choose TypedDict for simple typing, Pydantic for validation and automatic parsing, and JSON Schema when you need a standard format that can work across different systems and languages.**

## A Few Things to Remember!

### Structured Output Methods (`with_structured_output()`)

`with_structured_output()` allows Large Language Models (LLMs) to return responses in a predefined structure instead of free-form text. This makes the output easier to validate, parse, and integrate into applications.

There are two important approaches to remember:

- JSON Mode → The model directly generates a structured JSON response.
- Function Calling → The model returns structured data for calling predefined functions or tools.

![A diagram showing with_structured_output leading to JSON Mode and Function Calling, with JSON Mode producing JSON format and Function Calling producing function calls for agents.](https://miro.medium.com/v2/1*U59EWBvKX4btDfesbCjYOQ.png)

_Two common structured output approaches: JSON Mode for structured JSON and Function Calling for tool-based workflows._

Let’s look at both approaches in more detail.

### 1. JSON Mode

JSON Mode is used when the model directly generates its response in a **structured JSON format**.

It is useful when an application expects predictable JSON that can be easily processed programmatically.

**Supported by:** Claude, Gemini, and compatible models.

**Flow:**

```
Prompt
   ↓
JSON Mode
   ↓
Structured JSON Response
```

For example, instead of returning free-form text:

> **The customer liked the product quality, so the sentiment is positive.**

The model can return:

```json
{
  "summary": "Customer liked the product quality",
  "sentiment": "positive"
}
```

Now the application can access each piece of information through a predefined field.

### 2. Function Calling

Function Calling is used when the model needs to return structured data for **predefined functions or tools**.

This is especially useful when building applications where the model needs to interact with external tools, APIs, or agents.

**Commonly used with:** OpenAI

**Flow:**

```
Prompt
   ↓
Function Calling
   ↓
Execute Tool / Agent
   ↓
Structured Result
```

For example, if a user asks an AI assistant to send an email, the model can return structured information describing the required action:

```json
{
  "action": "send_email",
  "recipient": "user@example.com"
}
```

The application or agent can then use this information to execute the appropriate function or tool.

### When to Use JSON Mode and Function Calling?

The choice depends on what your application needs:

- JSON Mode → Best when you need clean, structured JSON for your application to process.
- Function Calling → Best when the model needs to call tools, interact with APIs, or work as part of an AI agent.

In simple terms:

> **Use JSON Mode when you need structured data. Use Function Calling when you need structured data plus an action.**

`with_structured_output()` provides a unified interface in LangChain for working with predictable, machine-readable outputs from supported models.

> **The goal of structured output is simple: make LLM responses predictable enough for applications to reliably process and use.**

## Key Takeaways

- Structured Output — Allows LLMs to return responses in a well-defined format instead of free-form text.
- **with_structured_output()** — Provides a convenient way to define and generate structured responses from supported models.
- TypedDict — A lightweight option for defining expected keys and value types without runtime validation.
- Pydantic — Provides structured schemas with runtime validation, defaults, type coercion, and field constraints.
- JSON Schema — Provides a standard, language-independent way to define structured data.
- Model Flexibility — Structured output can be used with different model integrations, including OpenAI and Hugging Face.
- JSON Mode — Allows models to directly generate responses in JSON format when supported.
- Function Calling — Allows models to return structured information by calling predefined functions or tools, making it useful for agents and tool-based workflows.
- Choosing the Right Approach — Use TypedDict for lightweight typing, Pydantic when validation is important, and JSON Schema when you need a standard format that can work across different systems and languages.

> **Structured output turns unpredictable LLM responses into well-defined data that applications can reliably process, validate, and use.**

## Conclusion

Structured output is one of the most useful techniques for making LLM applications more reliable and easier to integrate with software.

In this article, we started by understanding **why structured output is needed** and how it allows us to move from unpredictable, free-form text to well-defined data. We then explored LangChain’s `with_structured_output()` method and saw how it can work with different model integrations.

We explored three approaches for defining structured output:

- TypedDict — Lightweight and useful when we mainly need type hints and a basic structure.
- Pydantic — Useful when we need validation, defaults, type conversion, and constraints.
- JSON Schema — Useful when we need a standard, language-independent schema that can be shared across different systems.

We also saw how structured output can be used with both **OpenAI and Hugging Face models**, and briefly explored **JSON Mode** and **Function Calling** as other ways of working with structured responses.

The key idea is simple: **instead of asking an LLM to return text and then manually figuring out what that text means, we can define the structure we expect and let LangChain help us work with that structured result.**

This becomes especially important when building real-world applications such as **data extraction systems, APIs, RAG pipelines, and AI agents**, where the model’s output needs to be consumed by other parts of the application.

> **Structured output bridges the gap between natural-language LLM responses and the structured data that software applications need.**

In the next part, we’ll look at **Output Parsers in LangChain** and understand how they help transform and process model outputs.

### What’s Next?

So far, we have seen how **Structured Output** helps us make LLM responses more predictable and easier to process. We explored `with_structured_output()` and learned how **TypedDict, Pydantic, and JSON Schema** can be used to define the structure we expect from a model.

But there is another important way to control and process LLM responses: **Output Parsers**.

In the next part, we’ll explore **Output Parsers in LangChain** and understand how they help convert raw LLM responses into useful formats such as strings, JSON, structured data, and validated Pydantic objects.

We’ll cover:

- **StrOutputParser** — Parse an LLM response and return it as a plain string.
- **JsonOutputParser** — Parse LLM responses into JSON.
- **StructuredOutputParser** — Extract structured JSON data based on predefined field schemas.
- **PydanticOutputParser** — Use Pydantic models to enforce structure, validation, and type safety.
- Choosing the Right Output Parser — Understand which parser is appropriate for different use cases.

We’ll also build practical examples using both **OpenAI and Hugging Face models**, following the implementations in the project.

**_Next: Output Parsers in LangChain — turning raw LLM responses into structured and usable application data._**

> **Series:** Generative AI using LangChain — Part 5 of 18

## Connect with me

**_Connect with me on_**[**_LinkedIn_**](https://www.linkedin.com/in/shubhamnagar234/)**_,_**[**_GitHub_**](https://github.com/shubhamnagar234)**_,_**[**_X (Twitter)_**](https://x.com/nagarshubham234)**_, or explore my_**[**_Portfolio_**](https://shubhamnagar234.vercel.app/)**_._**
