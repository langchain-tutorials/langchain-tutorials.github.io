---
title: "Build Fast RAG Apps with Together AI and LlamaIndex"
description: "Learn how to build fast AI apps using LlamaIndex Together AI RAG in this step by step Python tutorial for developers looking to scale."
author_profile: true
read_time: true
comments: true
share: true
related: true
toc: true 
toc_sticky: true 
toc_icon: "list-ul"
tags: ["LlamaIndex", "Together AI", "RAG", "Python", "AI Development"]
featured: false
image: '/assets/images/together-ai-llamaindex-rag-tutorial.webp'
---
## Scale Your RAG Pipelines Fast

Scale your RAG pipelines fast by combining high-performance infrastructure with cutting-edge orchestration frameworks. Modern development requires robust enterprise architectures that can scale without incurring astronomical proprietary cloud costs. By pairing open-source orchestration with high-throughput APIs, you can build production-ready systems in minutes. This tutorial guides you through creating a performant retrieval augmented generation application from scratch.

## Architecture Overview of LlamaIndex Together AI RAG

Building a high-throughput **LlamaIndex Together AI RAG** system requires a clean, decoupled design pattern. Your application ingest pipeline processes raw data, chunks text, and embeds it via embedding models. These vector representations are stored inside a high-speed **vector database** for rapid **semantic search**. When a user submits a query, the **retrieval augmented generation** engine queries the index to fetch relevant context snippets.

The retrieved context is then injected into a prompt template and routed to an open-source model using the **Together AI API**. This setup ensures fast **LLM inference** while keeping operational costs exceptionally low. The architectural flow is outlined in the comparison and interaction matrix below.

| Pipeline Phase | Core Component | Technology Stack | Function |
| :--- | :--- | :--- | :--- |
| Ingestion | Document Parser | LlamaIndex Readers | Parses PDFs, text files, and HTML into nodes. |
| Embedding | Vector Embedder | SentenceTransformers / Together | Converts text chunks into dense vector embeddings. |
| Storage | Vector Database | Chroma / FAISS / Qdrant | Stores embeddings for efficient spatial indexing. |
| Generation | **LLM inference** | **Together AI API** | Executes generation via **open source LLMs**. |

## Environment Setup and Dependencies

Before writing any Python script, you must install the required client libraries and dependencies. Open your terminal and install **LlamaIndex Python** along with the Together AI integration package. Keeping your environment clean ensures your code runs smoothly without version conflicts.

```bash
pip install llama-index llama-index-llms-together llama-index-embeddings-together chromadb
```

Next, you need to configure your API credentials securely within your local environment. Sign up for a Together AI account, generate an API key, and export it as an environment variable. If you prefer persistent configurations, consider storing this key inside a secure `.env` file.

```bash
export TOGETHER_API_KEY="your_together_api_key_here"
```

You can verify that your environment is properly configured by running a quick diagnostic python snippet. This guarantees that your terminal session recognizes the required keys before you start building. If you are handling complex multi-agent setups or persistent workflows, you might also want to review how to [Build Persistent LangChain Agents Long-Running State]({% post_url 2027-01-02-build-persistent-langchain-agents-long-running-state %}).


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


## Initializing Together AI LLM and Embeddings in LlamaIndex

Configuring Together AI inside LlamaIndex is straightforward thanks to dedicated integration classes. You can leverage powerful **open source LLMs** like Llama 3 or Mistral directly through the Together AI endpoint. This approach gives you cloud-scale inference speeds without managing your own GPU clusters.

```python
import os
from llama_index.llms.together import TogetherLLM
from llama_index.embeddings.together import TogetherEmbedding
from llama_index.core import Settings

# Initialize the Together AI LLM
llm = TogetherLLM(
    model="meta-llama/Meta-Llama-3-70B-Instruct-Turbo",
    api_key=os.environ.get("TOGETHER_API_KEY")
)

# Initialize the Together AI Embedding model
embed_model = TogetherEmbedding(
    model="togethercomputer/m2-bert-80M-8k-retrieval",
    api_key=os.environ.get("TOGETHER_API_KEY")
)

# Set global defaults for LlamaIndex
Settings.llm = llm
Settings.embed_model = embed_model
Settings.chunk_size = 512
```

Setting these global configurations ensures that all subsequent indexing and querying operations use Together AI automatically. You no longer need to pass model instances explicitly to every single query engine or index constructor. For developers interested in alternative database backends like document stores, check out this guide on how to [Build RAG System LlamaIndex MongoDB]({% post_url 2027-01-01-build-rag-system-llamaindex-mongodb %}).

## Building the Document Ingestion and Vector Store Pipeline

Now that your inference and embedding engines are ready, you can build the data ingestion pipeline. You will load local documents, split them into optimal vector chunks, and persist them in a **vector database**. Chroma is an excellent choice for local development and rapid prototyping due to its lightweight setup.

```python
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader, StorageContext
from llama_index.vector_stores.chroma import ChromaVectorStore
import chromadb

# Create a local Chroma database client
db = chromadb.PersistentClient(path="./chroma_db")
chroma_collection = db.get_or_create_collection("together_rag_collection")

# Assign Chroma as the vector store backend for LlamaIndex
vector_store = ChromaVectorStore(chroma_collection=chroma_collection)
storage_context = StorageContext.from_defaults(vector_store=vector_store)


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


# Load documents from a sample directory
documents = SimpleDirectoryReader("./data").load_data()

# Build the vector index from documents
index = VectorStoreIndex.from_documents(
    documents,
    storage_context=storage_context,
)

print(f"Successfully indexed {len(documents)} documents into the vector store.")
```

This code snippet reads every file inside your `./data` directory, computes embeddings using Together AI, and stores the results locally. Your **vector database** is now primed to execute similarity searches whenever a user submits a query. If you plan to expand your application into multi-language environments or Rust-based runtimes, take a look at [Rust AI Agents LangChain Python]({% post_url 2027-01-01-rust-ai-agents-langchain-python %}).

## Executing Semantic Search and RAG Queries

With your index populated and persisted, you can construct a query engine to interact with your data. The query engine handles prompt augmentation by retrieving the top-k most relevant chunks from your vector store. It then passes both the context and the user query to the **Together AI API** for final text generation.

```python
# Create a query engine from the vector index
query_engine = index.as_query_engine(
    similarity_top_k=3,
    response_mode="compact"
)

# Execute a semantic search and generate a response
response = query_engine.query("What are the primary performance benefits of using open-source models?")

print("--- Generated Response ---")
print(response)

print("\n--- Source Nodes Retrieved ---")
for node in response.source_nodes:
    print(f"Score: {node.score:.4f} | Text Preview: {node.text[:100]}...")
```

This execution loop demonstrates the full power of a modern retrieval augmented generation pipeline. The system retrieves precise context blocks, minimizes hallucinations, and delivers accurate answers derived directly from your custom documents. For advanced agentic workflows that require custom tool execution, review this article on [LangChain Agent Tool Descriptions Guide]({% post_url 2026-12-29-langchain-agent-tool-descriptions-guide %}).

## Optimizing Performance and Production Configuration

Running a production-grade **LlamaIndex Together AI RAG** architecture requires careful tuning of retrieval and generation parameters. You should experiment with chunk sizes and overlap values to find the sweet spot for your specific dataset. Smaller chunks improve retrieval precision, while larger chunks provide richer surrounding context for the LLM.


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


```python
from llama_index.core.node_parser import SentenceSplitter

# Define a custom text splitter for fine-grained chunk control
text_splitter = SentenceSplitter(
    chunk_size=256,
    chunk_overlap=32
)

# Apply the custom parser to your ingestion workflow
nodes = text_splitter.get_nodes_from_documents(documents)
```

Additionally, you can leverage Together AI's streaming capabilities to reduce perceived latency for end users. Streaming responses token-by-token significantly improves user experience in chat-based interfaces and interactive applications. To evaluate your application's retrieval quality and guard against hallucinations, consider integrating testing frameworks like those discussed in [AI Agent Testing Frameworks LangSmith DeepEval]({% post_url 2026-12-31-ai-agent-testing-frameworks-langsmith-deepeval %}).

```python
# Enable streaming responses on your query engine
streaming_query_engine = index.as_query_engine(streaming=True)
streaming_response = streaming_query_engine.query("Summarize the key architectural patterns.")

for text in streaming_response.response_gen:
    print(text, end="", flush=True)
```

## Frequently Asked Questions (FAQs)

### What is the primary benefit of using Together AI with LlamaIndex?
Together AI provides ultra-fast, cost-effective inference for open-source models like Llama 3 and Mistral. When combined with LlamaIndex, you can build high-performance RAG pipelines without relying on expensive proprietary LLM APIs.

### How do I handle rate limits when querying the Together AI API?
You can implement exponential backoff logic using Python decorators or adjust your batch sizes during ingestion. Using smaller batch sizes for embedding generation prevents hitting API rate thresholds during massive document uploads.

### Can I use a different vector database instead of Chroma?
Yes, LlamaIndex supports dozens of vector databases including Pinecone, Milvus, Qdrant, and PGVector. You simply swap out the `StorageContext` and vector store initialization code to match your preferred database provider.

### How do I ensure my open-source LLM doesn't hallucinate during RAG?
You can tune the `similarity_top_k` parameter to retrieve more context, adjust the LLM temperature closer to zero for deterministic outputs, and use strict prompt templates. Integrating evaluation frameworks like DeepEval also helps monitor hallucination rates in production.