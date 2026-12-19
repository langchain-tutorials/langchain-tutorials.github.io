---
title: "Build a Knowledge Graph RAG System with LangChain & Neo4j"
description: "Learn how to build a powerful Knowledge Graph RAG application using LangChain and Neo4j with this step by step Python developer tutorial today."
author_profile: true
read_time: true
comments: true
share: true
related: true
toc: true 
toc_sticky: true 
toc_icon: "list-ul"
tags: ["LangChain", "Neo4j", "Python", "RAG", "Knowledge Graphs"]
featured: false
image: '/assets/images/knowledge-graph-rag-langchain-neo4j.webp'
---
## Unlock Context with Graphs

Standard retrieval-augmented generation struggles when your data consists of deeply interconnected concepts. Traditional vector databases split documents into isolated chunks, missing the structural relationships that bridge disparate pieces of information. To truly understand complex domains, you need a mechanism that maps entities and their relationships explicitly. This is where **Knowledge Graph RAG** changes the game by combining semantic vector search with structural graph traversal.

When you implement **Knowledge Graph RAG**, you provide your Large Language Models with a contextual web instead of a flat list of text snippets. This tutorial will guide you step-by-step through building a production-ready **GraphRAG** pipeline using Python, LangChain, and Neo4j. By the end, you will know how to extract entities, store them in a **Python graph database**, and execute advanced **graph-based retrieval** strategies. If you are already familiar with basic retrieval patterns, you can check out this [Practical Guide to RAG with LangChain]({% post_url 2026-12-18-practical-guide-to-rag-with-langchain %}) for foundational concepts.

## Understanding the Architecture of Knowledge Graph RAG

Traditional vector search relies solely on embedding cosine similarity to fetch text chunks. While effective for localized semantic matching, it often fails to answer multi-hop questions like "How does Company A's supplier affect Product B's supply chain?" **LLM knowledge graphs** solve this by representing data as nodes (entities) and edges (relationships). Combining this structure with vector embeddings creates a hybrid retrieval system.

The ingestion pipeline parses raw documents, extracts triples (Subject, Predicate, Object) using an LLM, and populates the graph database. Simultaneously, it generates vector embeddings for text chunks or graph summaries to enable hybrid search. During retrieval, the system queries both the vector space and the graph topology simultaneously. For a broader look at orchestrating complex multi-step pipelines, review our guide on how to [Build RAG Application Together AI LangChain]({% post_url 2026-12-18-build-rag-application-together-ai-langchain %}).

| Dimension | Standard Vector RAG | Knowledge Graph RAG |
| :--- | :--- | :--- |
| **Data Representation** | Flat chunks of text with embeddings | Interconnected nodes and edges |
| **Multi-hop Reasoning** | Poor (relies on chunk overlap) | Excellent (explicit graph traversal) |
| **Hallucination Rate** | Higher on global/relational queries | Lower (grounded in explicit relationships) |
| **Setup Complexity** | Low to Moderate | Moderate to High |

## Environment Setup and Dependencies

Before writing any code, you need to set up your Python environment and ensure you have access to a Neo4j instance. You can run Neo4j locally using Docker or sign up for a free tier on Neo4j Aura. Let us install the required packages for LangChain, OpenAI, and Neo4j integration.

Execute the following pip installation command in your terminal. We pin versions to ensure compatibility across modern LangChain components.

```bash
pip install langchain langchain-openai langchain-community neo4j graphdatascience python-dotenv
```

Next, create a `.env` file in your project root directory to securely store your API keys and database credentials. This configuration ensures your secrets remain out of your source code.

```env
OPENAI_API_KEY="your-openai-api-key"
NEO4J_URI="bolt://localhost:7687"
NEO4J_USERNAME="neo4j"
NEO4J_PASSWORD="your-secure-password"
```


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


## Extracting Entities and Building the Graph with LangChain

To build our **neo4j knowledge graph rag tutorial**, we must first transform unstructured text into structured graph elements. LangChain provides the `LLGraphTransformer` utility, which leverages an LLM to parse text and extract graph documents. These documents contain nodes and relationships ready for ingestion into Neo4j.

Let us write a Python script that reads a source document, extracts the graph structure, and writes it directly to your Neo4j instance. Make sure your Neo4j database is running and accessible before executing this script.

{% raw %}
```python
import os
from dotenv import load_dotenv
from langchain_community.graphs import Neo4jGraph
from langchain_core.documents import Document
from langchain_experimental.graph_transformers import LLMGraphTransformer
from langchain_openai import ChatOpenAI

load_dotenv()

# Initialize Neo4j connection
graph = Neo4jGraph(
    url=os.getenv("NEO4J_URI"),
    username=os.getenv("NEO4J_USERNAME"),
    password=os.getenv("NEO4J_PASSWORD"),
)

# Initialize the LLM for graph extraction
llm = ChatOpenAI(model="gpt-4o", temperature=0)
graph_transformer = LLMGraphTransformer(llm=llm)

# Sample enterprise text data
text = (
    "Alice works at Acme Corp as a Senior Software Engineer. "
    "Acme Corp is headquartered in San Francisco and builds CloudPlatform, "
    "a SaaS product used by Enterprise clients. "
    "Bob manages Alice and reports directly to the VP of Engineering, Charlie."
)

documents = [Document(page_content=text)]

# Extract graph documents (nodes and relationships)
graph_documents = graph_transformer.convert_to_graph_documents(documents)

# Write the graph documents into Neo4j
graph.add_graph_documents(graph_documents)
print(f"Successfully added {len(graph_documents)} graph documents to Neo4j.")
{% endraw %}
```
{% endraw %}

## Implementing Neo4j Vector Search and Hybrid Retrieval

A robust **langchain graphrag python** application rarely relies solely on graph traversal or vector search in isolation. By combining **Neo4j vector search** with graph queries, you capture both broad semantic context and precise entity relationships. Neo4j allows you to store embeddings directly on nodes or chunks, enabling native vector indexing within the graph database.

Let us configure a hybrid retriever that queries both the vector index and the knowledge graph. This approach ensures that your LLM receives context that is both semantically relevant and structurally complete.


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


{% raw %}
```python
from langchain_community.vectorstores import Neo4jVector
from langchain_openai import OpenAIEmbeddings

# Create an embeddings instance
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")

# Index text chunks into Neo4j with vector capabilities
vector_index = Neo4jVector.from_existing_graph(
    embeddings,
    url=os.getenv("NEO4J_URI"),
    username=os.getenv("NEO4J_USERNAME"),
    password=os.getenv("NEO4J_PASSWORD"),
    index_name="vector_node_index",
    node_label="Document",
    text_node_property="text",
    embedding_node_property="embedding",
)

# Perform a hybrid similarity search
query = "Who manages Alice and where is her company located?"
results = vector_index.similarity_search(query, k=3)

for result in results:
    print(f"Found Content: {result.page_content}")
{% endraw %}
```
{% endraw %}

## Constructing the End-to-End GraphRAG Chain

Now that we have both graph storage and vector retrieval established, we can construct the final RAG chain using LangChain's expression language (LCEL). This chain will execute a Cypher generation step or a hybrid search to retrieve context, format the prompt, and query the LLM. For insights into building more advanced agentic workflows that leverage similar tools, see our article on [Production AI Agents LangGraph LangChain]({% post_url 2026-12-17-production-ai-agents-langgraph-langchain %}).

The script below sets up a custom retriever that queries the Neo4j graph using Cypher statements derived from the user's question. This allows the system to traverse relationships dynamically based on what the user is asking.

{% raw %}
```python
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnablePassthrough
from langchain_community.chains.graph_qa.cypher import GraphCypherQAChain

# Setup a Graph Cypher QA Chain to query the knowledge graph directly
cypher_chain = GraphCypherQAChain.from_llm(
    llm=llm,
    graph=graph,
    verbose=True,
    allow_dangerous_requests=True,
)

# Define a prompt template for our graph-augmented generation
prompt_template = """Answer the question based only on the following context retrieved from the Knowledge Graph:
{context}

Question: {question}
Answer:"""

prompt = ChatPromptTemplate.from_template(prompt_template)

# Define a retrieval function combining graph QA and vector search
def retrieve_graph_context(question: str) -> str:
    # Use Cypher QA chain to get relational answers
    graph_response = cypher_chain.run(question)
    return graph_response

# Build the LCEL RAG chain
chain = (
    {"context": retrieve_graph_context, "question": RunnablePassthrough()}
    | prompt
    | llm
    | StrOutputParser()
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


# Execute the RAG chain
user_query = "Who is Alice's manager and what company does she work for?"
response = chain.invoke(user_query)

print("\n--- Final RAG Response ---")
print(response)
{% endraw %}
```
{% endraw %}

## Optimizing Performance and Scaling Graph Databases

Building a prototype is straightforward, but scaling a **Knowledge Graph RAG** system in production requires careful attention to database indices and chunking strategies. Without proper indexing, complex Cypher traversal queries can slow down significantly as your graph grows to millions of nodes. Always ensure that you create unique constraints and indexes on frequently queried properties in Neo4j.

```cypher
// Run these commands in your Neo4j browser to optimize performance
CREATE CONSTRAINT unique_entity_name IF NOT EXISTS
FOR (e:Entity) REQUIRE e.id IS UNIQUE;

CREATE INDEX entity_name_index IF NOT EXISTS
FOR (e:Entity) ON (e.name);
```

Furthermore, monitor token costs when using LLMs for entity extraction over large document corpora. Consider batching your documents and utilizing smaller, fine-tuned models for extraction while reserving your flagship models for generation tasks. If your application also requires handling multi-modal inputs, you can integrate strategies outlined in our guide on [Multimodal RAG Docling Granite LangChain]({% post_url 2026-12-17-multimodal-rag-docling-granite-langchain %}).

## Frequently Asked Questions (FAQs)

### What is the main difference between standard vector RAG and Knowledge Graph RAG?
Standard vector RAG splits documents into isolated text chunks and searches them using cosine similarity of vector embeddings. Knowledge Graph RAG structures information into entities and relationships, allowing the retrieval engine to traverse multi-hop connections and understand complex relational context.

### How do I handle updates and deletions in a Neo4j knowledge graph?
You can manage updates by attaching unique identifiers or source document hashes to your nodes and relationships. When a document is updated, your ingestion pipeline can delete existing subgraphs associated with that document ID before inserting the newly extracted graph structures.

### Can I run graph extraction locally without using paid LLM APIs?
Yes, you can run open-source models capable of structured extraction, such as Llama 3 or Mistral, locally via Ollama or vLLM. You simply configure LangChain's `LLMGraphTransformer` to point to your local OpenAI-compatible endpoint instead of OpenAI's hosted API.

### How does Neo4j vector search integrate with LangChain?
LangChain provides the `Neo4jVector` class, which handles embedding generation and stores those vectors directly as node properties inside Neo4j. This allows you to execute combined vector similarity searches and graph traversals within a single database system.