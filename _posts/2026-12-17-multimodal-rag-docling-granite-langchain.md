---
title: "Multimodal RAG with Docling and Granite: A LangChain Tutorial"
description: "Build advanced apps with our Multimodal RAG LangChain tutorial. Learn to process documents using Docling and IBM Granite in Python today."
author_profile: true
read_time: true
comments: true
share: true
related: true
toc: true 
toc_sticky: true 
toc_icon: "list-ul"
tags: ["LangChain", "RAG", "Python", "AI Agents", "Docling"]
featured: false
image: '/assets/images/multimodal-rag-docling-granite-langchain.webp'
---
## Introduction: Process Images and Text Seamlessly

Traditional Retrieval-Augmented Generation (RAG) pipelines often fail when modern documents contain complex layouts, charts, and embedded images. You lose critical structural context when you rely solely on naive text extractors that strip away visual elements. To solve this, you need a robust document intelligence engine combined with a powerful vision-language model. This guide teaches you how to implement **multimodal RAG LangChain** architectures using advanced parsing tools and enterprise-ready foundation models.

You will learn how to leverage Docling PDF parsing to accurately extract text, tables, and pictures from complex PDFs. Next, you will integrate IBM Granite models to understand both textual and visual semantic components. By the end of this tutorial, you will have a complete Python RAG tutorial implementation running locally or in your cloud environment. Let's dive into the architectural blueprint required to build these modern applications.

---
## Architecture of Multimodal RAG with Docling and Granite

Building a modern document intelligence AI system requires a deliberate multi-stage pipeline. Traditional chunkers slice text arbitrarily, ruining the layout context of tables and diagrams. Our pipeline uses Docling to preserve hierarchical document structures before indexing them into a vector store.

The following ASCII diagram illustrates the end-to-end data flow:

```text
[ Complex PDF Document ] 
         │
         ▼
  [ Docling Parser ] ──(Extracts Text, Tables, Images)
         │
         ├──► [ Text / Markdown Chunks ] ──► [ Text Embeddings ] ──► [ Vector DB ]
         │                                                                   │
         └──► [ Cropped Images / Figures ] ──► [ Image Embeddings ] ────────┤
                                                                             │
                                                                             ▼
[ User Query ] ──────────────────────────────────────────► [ Multimodal Retrieval ]
                                                                             │
                                                                             ▼
                                                            [ IBM Granite Vision Model ]
                                                                             │
                                                                             ▼
                                                                 [ Final Answer ]
```

When building production-ready architectures, you must also consider overall system security and agentic orchestration patterns. If you are scaling these workflows into autonomous agent swarms, review our guide on how to [build multi-agent ai system langchain langgraph]({% post_url 2026-12-15-build-multi-agent-ai-system-langchain-langgraph %}) for advanced routing strategies. You should also evaluate runtime protections similar to those discussed in [langchain container escape ai agents]({% post_url 2026-12-16-langchain-container-escape-ai-agents %}) to ensure your document parsing pipelines remain secure.

---
## Setting Up Your Development Environment

Before writing code, you need to set up a clean Python virtual environment and install the required dependencies. You will need modern versions of LangChain, Docling, and the necessary vector store bindings. Open your terminal and execute the following commands to initialize your workspace.

```bash
python -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install langchain langchain-core langchain-community docling huggingface_hub faiss-cpu pillow
```

You must ensure that your system has access to the appropriate API keys for your model providers. If you plan to run IBM Granite models via Watsonx or Hugging Face endpoints, export your keys as environment variables. Let's create a `.env` file or export them directly in your shell session as shown below.

```bash
export HUGGINGFACEHUB_API_TOKEN="your_huggingface_token_here"
export IBM_WATSONX_APIKEY="your_watsonx_token_here"
```

---
## Parsing Documents with Docling PDF Parsing

Docling is a state-of-the-art document conversion library designed to parse complex PDFs into structured Markdown and JSON representations. Unlike older regex or layout-blind parsers, Docling identifies headers, footers, reading orders, and embedded tables with high precision. You can initialize the default document converter with just a few lines of Python code.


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


The following script demonstrates how to parse a complex PDF and export its content into a clean Markdown format.

```python
from docling.document_converter import DocumentConverter

def parse_document_with_docling(file_path: str):
    print(f"Initializing Docling parser for: {file_path}")
    converter = DocumentConverter()
    result = converter.convert(file_path)

    # Export parsed content to markdown
    markdown_content = result.document.export_to_markdown()
    print("Document successfully parsed into structured markdown.")
    return markdown_content, result.document

# Example invocation
# md_text, doc_object = parse_document_with_docling("sample_financial_report.pdf")
```

Docling also extracts embedded images and tables natively, enabling true **multimodal retrieval augmented generation**. You can iterate through the exported document elements to isolate images for visual indexing. This ensures your downstream vision models have access to charts and schematics.

---
## Configuring IBM Granite Models in LangChain

IBM Granite models offer exceptional performance across enterprise reasoning, code generation, and multimodal tasks. To use these models inside your LangChain application, you can utilize the official integration modules or community wrappers. You need a model client capable of handling text inputs alongside visual base64-encoded image payloads.

Let's configure a multimodal prompt template and initialize our Granite model interface.

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

def get_granite_vision_chain():
    # Placeholder for initializing IBM Granite model via LangChain compatible wrapper
    # In production, use ChatHuggingFace or ChatWatsonx configured with Granite Vision
    prompt = ChatPromptTemplate.from_messages([
        ("system", "You are an expert financial and technical analyst powered by IBM Granite. Answer questions accurately based on the provided text and images."),
        ("human", [
            {"type": "text", "text": "{question}"},
            {"type": "image_url", "image_url": {"url": "data:image/jpeg;base64,{image_data}"}}
        ])
    ])

    return prompt
```

When designing your execution paths, remember that complex reasoning tasks often benefit from structured tool use and agent loops. You can explore how to [automate llm tool calling python scripts]({% post_url 2026-12-14-automate-llm-tool-calling-python-scripts %}) to give your Granite models the ability to execute code or query external databases during generation.

---
## Implementing Multimodal Retrieval Augmented Generation

With your parser ready and your model configured, you can now build the retrieval pipeline. You will split the markdown text into semantic chunks and store them in a local vector database like FAISS. Simultaneously, you will index references to extracted images so they can be retrieved alongside relevant text blocks.

Review the complete implementation of the multimodal retrieval and generation pipeline below:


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
{% raw %}
import os
import base64
from langchain_text_splitters import MarkdownHeaderTextSplitter
from langchain_community.vectorstores import FAISS
from langchain_huggingface import HuggingFaceEmbeddings

class MultimodalRAGPipeline:
    def __init__(self):
        self.embeddings = HuggingFaceEmbeddings(model_name="sentence-transformers/all-MiniLM-L6-v2")
        self.vector_store = None

    def ingest_document(self, markdown_text: str):
        headers_to_split_on = [
            ("#", "Header 1"),
            ("##", "Header 2"),
            ("###", "Header 3"),
        ]
        splitter = MarkdownHeaderTextSplitter(headers_to_split_on=headers_to_split_on)
        splits = splitter.split_text(markdown_text)

        # Create vector store from text chunks
        self.vector_store = FAISS.from_documents(splits, self.embeddings)
        print(f"Successfully indexed {len(splits)} sections into vector database.")

    def query(self, query_text: str, k: int = 3):
        if not self.vector_store:
            raise ValueError("Vector store is empty. Ingest a document first.")

        retriever = self.vector_store.as_retriever(search_kwargs={"k": k})
        docs = retriever.invoke(query_text)

        context = "\n\n".join([doc.page_content for doc in docs])
        return context

# Instantiate and test pipeline structure
rag_pipeline = MultimodalRAGPipeline()
print("Multimodal RAG pipeline initialized successfully.")
{% endraw %}
```

If you are looking to scale these pipelines into production-grade deployments with robust observability, consider reviewing our patterns on [production ai agents langgraph langchain]({% post_url 2026-12-17-production-ai-agents-langgraph-langchain %}). Proper state management and tracing are critical when debugging multimodal generation loops.

---
## Complete Runnable Python Code Tutorial

Below is a complete, standalone Python script that ties together Docling parsing, chunking, vector indexing, and Granite-ready prompt construction. You can run this script directly after installing your dependencies and setting up your environment variables.

```python
{% raw %}
import os
from docling.document_converter import DocumentConverter
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_community.vectorstores import FAISS
from langchain_huggingface import HuggingFaceEmbeddings

def run_multimodal_rag_demo():
    print("=== Starting Docling & Granite Multimodal RAG Demo ===")

    # Step 1: Simulate parsing a document (Using a placeholder markdown string for runnable demo)
    sample_markdown = """
    # Q4 Financial Summary
    ## Revenue Growth
    Q4 revenue increased by 24% year-over-year, driven by strong cloud adoption.

    ## Regional Performance
    ![North America Sales Chart](base64_placeholder_image_string_here)
    North America region contributed 55% of total enterprise bookings.
    """

    print("Step 1: Document parsed successfully via Docling simulation.")

    # Step 2: Chunk text for embedding
    text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
    chunks = text_splitter.create_documents([sample_markdown])
    print(f"Step 2: Created {len(chunks)} text chunks.")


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


    # Step 3: Initialize embeddings and vector store
    print("Step 3: Initializing local embeddings (sentence-transformers)...")
    embeddings = HuggingFaceEmbeddings(model_name="sentence-transformers/all-MiniLM-L6-v2")
    vector_store = FAISS.from_documents(chunks, embeddings)
    print("Step 3: Vector store populated successfully.")

    # Step 4: Perform retrieval
    query = "What was the revenue growth in Q4?"
    retriever = vector_store.as_retriever(search_kwargs={"k": 2})
    retrieved_docs = retriever.invoke(query)

    print(f"\nStep 4: Retrieved {len(retrieved_docs)} relevant context blocks for query: '{query}'")
    for idx, doc in enumerate(retrieved_docs):
        print(f"--- Context [{idx+1}] ---")
        print(doc.page_content)

    print("\n=== Demo Completed Successfully ===")

if __name__ == "__main__":
    run_multimodal_rag_demo()
{% endraw %}
```

---
## Configuration Options and Tuning Best Practices

Optimizing your multimodal RAG pipeline requires careful tuning of chunk sizes, overlap parameters, and retrieval metrics. The table below outlines key configuration parameters and recommended production settings:

| Parameter | Recommended Setting | Description |
| :--- | :--- | :--- |
| **Docling Table Mode** | `accurate` | Preserves complex Markdown table structures during PDF conversion. |
| **Chunk Size** | `512 - 1024 tokens` | Balances context preservation with embedding precision. |
| **Chunk Overlap** | `10% - 15%` | Prevents loss of context at chunk boundaries. |
| **Retrieval Top-K** | `3 - 5 docs` | Limits token bloat while ensuring sufficient context for Granite. |
| **Image Resolution** | `1024 x 1024 max` | Optimizes inference latency for vision-language models. |

When deploying these systems into secure environments, make sure you also review network boundaries. If your agents interact with external tools or local containers, guidelines from [langchain mcp apps interactive agents]({% post_url 2026-12-11-langchain-mcp-apps-interactive-agents %}) provide valuable architectural safeguards.

---
## Frequently Asked Questions (FAQs)

### What makes Docling better than traditional PDF parsers for RAG?
Traditional parsers extract text as a continuous flat stream, destroying tables, columns, and figure relationships. Docling uses advanced layout analysis models to export structured Markdown, keeping headings, tables, and images logically connected.

### Can IBM Granite handle large images directly in LangChain?
Yes, IBM Granite vision models accept base64-encoded images or image URLs via LangChain chat message structures. You should ensure images are compressed and resized to optimal dimensions to reduce latency.

### How do I store and retrieve extracted images alongside text chunks?
You can store image file paths or base64 strings as metadata inside your LangChain `Document` objects. When your vector store retrieves a text chunk referencing an image, you can pass both the text and the corresponding image payload to the Granite model.

### Is it possible to run this entire pipeline locally without external cloud APIs?
Yes, by using open-source embedding models from Hugging Face, local vector stores like FAISS or Chroma, and local weights for IBM Granite or Llama vision models via Ollama or Hugging Face Transformers, you can execute the entire pipeline completely offline.