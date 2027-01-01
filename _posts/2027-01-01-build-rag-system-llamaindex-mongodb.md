---
title: "Build a RAG System with LlamaIndex and MongoDB Atlas"
description: "Learn how to build a smart RAG System with LlamaIndex and MongoDB Atlas in this hands on python tutorial for ai developers ready to scale data."
author_profile: true
read_time: true
comments: true
share: true
related: true
toc: true 
toc_sticky: true 
toc_icon: "list-ul"
tags: ["LlamaIndex", "MongoDB", "Python", "RAG", "Vector Search"]
featured: false
image: '/assets/images/build-rag-system-llamaindex-mongodb.webp'
---
Scale your LLM data effortlessly. You need more than a generic language model to make your enterprise data useful for generative AI applications. By connecting private knowledge bases to powerful language models via Retrieval-Augmented Generation, you can eliminate hallucinations and provide grounded answers. 

This comprehensive developer guide covers how to build a RAG system with LlamaIndex and MongoDB Atlas. You will learn how to set up an enterprise-grade document indexing pipeline using Python. Let's dive deep into the architecture, setup, and code required to deploy a production-ready LlamaIndex MongoDB RAG engine.

## Understanding the RAG Architecture with LlamaIndex and MongoDB

Building a robust generative AI retrieval system requires clean separation between data storage, vector embeddings, and generation. MongoDB Atlas provides a scalable, distributed document database with native vector search capabilities. LlamaIndex acts as the orchestration layer that connects your data sources to LLMs.

```
+------------------+     +-------------------+     +---------------------+
|   Raw Documents  | --> | LlamaIndex Parser | --> | Embedding Generator |
+------------------+     +-------------------+     +---------------------+
                                                              |
                                                              v
+------------------+     +-------------------+     +---------------------+
|   LLM Generation | <-- | LlamaIndex Engine | <-- | MongoDB Vector Store|
+------------------+     +-------------------+     +---------------------+
```

In this architecture, raw files are loaded, chunked, and converted into dense vector representations. These vectors are persisted inside MongoDB Atlas Vector Search collections alongside their metadata. When you query the system, the query string is vectorized and matched against the database using cosine similarity or dot product algorithms.

## Prerequisites and Environment Setup

Before writing any Python code, you need to configure your development environment and install the required dependencies. You must have Python 3.10 or higher installed on your local machine along with an active MongoDB Atlas cluster. You will also need an OpenAI API key for generating embeddings and running the LLM completion engine.

Run the following command in your terminal to install the necessary packages for this llamaindex python tutorial. We need the core library, the MongoDB integration, and the OpenAI integration modules.

```bash
pip install llama-index llama-index-vector-stores-mongodb pymongo openai
```

Next, configure your environment variables securely inside a `.env` file in your project root. Never hardcode your API keys or database connection strings directly into production source code.

```env
OPENAI_API_KEY="sk-your-openai-api-key-here"
MONGO_URI="mongodb+srv://username:password@cluster.mongodb.net/?retryWrites=true&w=majority"
```

If you are expanding your stack to include agentic workflows, you might also want to explore our guide on [Build RAG Agent Nvidia Nemotron Langchain]({% post_url 2025-12-29-build-rag-agent-nvidia-nemotron-langchain %}) for alternative architectural patterns. Similarly, if you are designing sophisticated multi-agent orchestration frameworks, review [Open Source AI Coding Agents LangGraph]({% post_url 2025-12-30-open-source-ai-coding-agents-langgraph %}) for production tips.

## Configuring MongoDB Atlas Vector Search

MongoDB Atlas Vector Search allows you to store high-dimensional vectors directly inside your JSON documents. You need to create a dedicated database and collection to store your indexed documentation chunks. Log into your MongoDB Atlas dashboard and create a cluster if you have not already done so.

Create a database named `enterprise_kb` and a collection named `rag_documents`. Next, you must configure a Vector Search Index on this collection via the Atlas UI or JSON API. The index definition maps your embedding fields and specifies the exact distance metric you wish to use.


<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-2784742237479601"
     crossorigin="anonymous"></script>
<ins class="adsbygoogle"
     style="display:block; text-align:center;"
     data-ad-layout="in-article"
     data-ad-format="fluid"
     data-ad-client="ca-pub-2784742237479601"
     data-ad-slot="7340313511"></ins>
<script>
     (adsbygoogle = window.adsbygoogle || []).push({});
</script>


Use the following JSON schema to define your vector search index inside the MongoDB Atlas console. This configuration assumes your embedding dimension is 1536, which matches OpenAI's `text-embedding-3-small` model.

```json
{
  "fields": [
    {
      "type": "vector",
      "path": "embedding",
      "numDimensions": 1536,
      "similarity": "cosine"
    }
  ]
}
```

Once the index status changes from "Pending" to "Active", your database is ready to accept vector queries. This setup ensures blazing-fast retrieval even as your document corpus scales to millions of records.

## Writing the Document Indexing Pipeline

You are now ready to ingest raw documents and store their vector embeddings in MongoDB. Create a new Python file named `ingest.py` and import the core LlamaIndex and MongoDB components. We will use `MongoDBAtlasVectorSearch` to bridge LlamaIndex data structures with your database cluster.

Initialize your MongoDB client using PyMongo and establish a secure connection to your Atlas cluster. Then, define the database and collection names where your vector store will persist the node embeddings.

```python
import os
from dotenv import load_dotenv
from pymongo import MongoClient
from llama_index.core import Settings, SimpleDirectoryReader, VectorStoreIndex, StorageContext
from llama_index.vector_stores.mongodb import MongoDBAtlasVectorSearch
from llama_index.embeddings.openai import OpenAIEmbedding

load_dotenv()

# Initialize MongoDB client
mongo_client = MongoClient(os.environ["MONGO_URI"])
db_name = "enterprise_kb"
collection_name = "rag_documents"
mongodb_collection = mongo_client[db_name][collection_name]

print("Successfully connected to MongoDB Atlas.")
```

Next, configure the global LlamaIndex settings to use OpenAI embeddings and language models. This step ensures that every document chunk processed by the framework is automatically converted into a dense vector.

```python
# Configure global settings
Settings.embed_model = OpenAIEmbedding(model="text-embedding-3-small")
Settings.chunk_size = 512
Settings.chunk_overlap = 50

# Set up the MongoDB vector store abstraction
vector_store = MongoDBAtlasVectorSearch(
    mongodb_client=mongo_client,
    db_name=db_name,
    collection_name=collection_name,
    vector_index_name="default"
)

storage_context = StorageContext.from_defaults(vector_store=vector_store)
print("Vector store storage context initialized.")
```

Finally, load your raw text files from a local directory, parse them into nodes, and insert them into the vector store. You can create a folder named `data` and drop sample markdown or text files inside it before executing the script.

```python
# Load documents from local directory
documents = SimpleDirectoryReader("./data").load_data()

# Construct the vector index and persist nodes to MongoDB Atlas
index = VectorStoreIndex.from_documents(
    documents,
    storage_context=storage_context,
)


<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-2784742237479601"
     crossorigin="anonymous"></script>
<ins class="adsbygoogle"
     style="display:block; text-align:center;"
     data-ad-layout="in-article"
     data-ad-format="fluid"
     data-ad-client="ca-pub-2784742237479601"
     data-ad-slot="7340313511"></ins>
<script>
     (adsbygoogle = window.adsbygoogle || []).push({});
</script>


print(f"Successfully indexed {len(documents)} documents into MongoDB Atlas.")
```

Execute your ingestion script via the terminal to populate your database. You can verify the inserted documents directly inside the MongoDB Atlas data explorer. Each document will contain the original text chunk, metadata, and the 1536-dimensional floating-point array under the `embedding` field.

## Building the Query and Retrieval Engine

With your data safely indexed in MongoDB Atlas, you can now build the retrieval and generation pipeline. Create a new Python file named `query.py` to handle user questions and generate accurate answers. The query engine connects to the existing vector store without requiring a re-ingestion of your data.

We will initialize the MongoDB vector store connection and load the existing index directly from Atlas. This decouples your ingestion pipeline from your serving application, which is a best practice in enterprise software development.

```python
import os
from dotenv import load_dotenv
from pymongo import MongoClient
from llama_index.core import Settings, VectorStoreIndex, StorageContext
from llama_index.vector_stores.mongodb import MongoDBAtlasVectorSearch
from llama_index.embeddings.openai import OpenAIEmbedding
from llama_index.llms.openai import OpenAI

load_dotenv()

# Initialize MongoDB client and connection
mongo_client = MongoClient(os.environ["MONGO_URI"])
db_name = "enterprise_kb"
collection_name = "rag_documents"

# Configure models
Settings.llm = OpenAI(model="gpt-4o-mini", temperature=0.0)
Settings.embed_model = OpenAIEmbedding(model="text-embedding-3-small")

# Connect to the existing MongoDB vector store
vector_store = MongoDBAtlasVectorSearch(
    mongodb_client=mongo_client,
    db_name=db_name,
    collection_name=collection_name,
    vector_index_name="default"
)

storage_context = StorageContext.from_defaults(vector_store=vector_store)
index = VectorStoreIndex.from_vector_store(vector_store)

print("Query engine context loaded successfully.")
```

Now, instantiate the query engine and execute a test prompt against your private knowledge base. You can adjust the `similarity_top_k` parameter to control how many context chunks are retrieved for each user prompt.

```python
# Create the query engine instance
query_engine = index.as_query_engine(similarity_top_k=3)

# Execute a query
user_query = "What are the core security policies outlined in our enterprise guidelines?"
response = query_engine.query(user_query)

print("\n--- User Query ---")
print(user_query)
print("\n--- Generated Response ---")
print(response)
```

Run your query script to verify that the system successfully fetches relevant chunks from MongoDB and synthesizes a precise answer. If you want to optimize your agentic applications further, consider reviewing [LangChain Agent Tool Descriptions Guide]({% post_url 2025-12-29-langchain-agent-tool-descriptions-guide %}) for writing cleaner tool interfaces.

## Advanced Optimization and Filtering Techniques


<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-2784742237479601"
     crossorigin="anonymous"></script>
<ins class="adsbygoogle"
     style="display:block; text-align:center;"
     data-ad-layout="in-article"
     data-ad-format="fluid"
     data-ad-client="ca-pub-2784742237479601"
     data-ad-slot="7340313511"></ins>
<script>
     (adsbygoogle = window.adsbygoogle || []).push({});
</script>


Production applications often require metadata filtering alongside vector similarity search. MongoDB Atlas allows you to combine traditional BSON queries with vector search pipelines seamlessly. You can pass metadata filters into your LlamaIndex retriever to restrict search results to specific departments, dates, or security tiers.

The following code snippet demonstrates how to apply metadata filtering during retrieval using LlamaIndex filters. This ensures that users only retrieve documents they are explicitly authorized to view.

```python
from llama_index.core.vector_stores import MetadataFilters, ExactMatchFilter

# Define metadata filters for secure retrieval
filters = MetadataFilters(
    filters=[
        ExactMatchFilter(key="category", value="engineering")
    ]
)

# Create a filtered retriever
retriever = index.as_retriever(
    similarity_top_k=3,
    filters=filters
)

# Retrieve nodes matching the filter criteria
nodes = retriever.retrieve("How do we deploy microservices?")
for node in nodes:
    print(f"Score: {node.score:.4f} | Text: {node.text[:100]}...")
```

By leveraging MongoDB's powerful indexing engine, you can index metadata fields like author, creation date, and access control lists. This hybrid search approach guarantees high relevance and strict data governance compliance.

## Monitoring and Evaluating Your RAG System

Deploying a generative AI application to production requires continuous evaluation to measure retrieval accuracy and response faithfulness. Poor retrieval leads to hallucinations, while poor generation leads to unhelpful answers. You should implement automated evaluation harnesses to test your pipeline against a golden dataset of questions and answers.

If you are building advanced evaluation pipelines, we recommend reading our tutorials on [Building Production AI Agent Evaluation Harness Langchain]({% post_url 2025-12-28-building-production-ai-agent-evaluation-harness-langchain %}) and [AI Agent Testing Frameworks Langsmith Deepeval]({% post_url 2025-12-31-ai-agent-testing-frameworks-langsmith-deepeval %}). These guides provide deep insights into tracking token latency, answer relevance, and context precision across complex multi-step workflows.

## Frequently Asked Questions (FAQs)

### What is the primary benefit of using MongoDB Atlas Vector Search with LlamaIndex?
MongoDB Atlas allows you to store your application operational data and vector embeddings in a single unified database. This eliminates the operational overhead of maintaining a separate standalone vector database, simplifying your backup, scaling, and security architectures.

### How do I handle document updates and deletions in LlamaIndex and MongoDB?
LlamaIndex assigns unique identifiers to each ingested node, which are persisted as document IDs in MongoDB Atlas. You can update or delete specific documents in your MongoDB collection by matching their IDs and re-running your indexing or deletion routines.

### Can I run local open-source embedding models instead of OpenAI?
Yes, LlamaIndex supports a wide variety of embedding providers, including HuggingFace, Ollama, and Sentence Transformers. You can easily swap `OpenAIEmbedding` for a local model provider without altering your MongoDB Atlas schema.

### How do I scale vector search performance for millions of documents?
You can optimize query performance in MongoDB Atlas by tuning the `numLists` parameter in your vector search index definition. Additionally, scaling your Atlas cluster tier ensures sufficient memory and CPU resources for high-throughput vector math operations.