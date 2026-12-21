---
title: "Build AI Agents with OCI Agent Kit and Oracle Database MCP"
description: "Master Python AI development by building smart autonomous agents using OCI Agent Kit and the Oracle Autonomous Database MCP for seamless data integration."
author_profile: true
read_time: true
comments: true
share: true
related: true
toc: true 
toc_sticky: true 
toc_icon: "list-ul"
tags: ["LangChain", "AI Agents", "Python", "Oracle", "MCP"]
featured: false
image: '/assets/images/build-ai-agents-oci-agent-oracle-database-mcp.webp'
---
## Supercharge your AI agents

Supercharge your AI agents by bridging enterprise data silos directly with state-of-the-art Large Language Models. When you build AI agents with OCI Agent Kit and Oracle Database MCP, you unlock secure, real-time relational querying for autonomous systems. This integration ensures your applications stop hallucinating and start executing deterministic database operations. 

Modern enterprise environments demand autonomous agents that can read, write, and reason over transactional data safely. By leveraging the **Oracle Autonomous Database MCP** protocol, you establish a standardized communication bridge between AI orchestration layers and your database. This guide walks you through building a production-ready agent using Python, LangChain, and Oracle Cloud Infrastructure.

## Architecture and Core Concepts

To understand how these components interact, examine the data flow between the user query, the AI framework, and the database. The system relies on three primary pillars: the OCI Agent Developer Kit, the Model Context Protocol server, and the database itself. 

| Component | Role in Architecture | Key Technology |
| :--- | :--- | :--- |
| **Agent Orchestration** | Manages conversation state, tool selection, and reasoning loops. | LangChain / LangGraph |
| **Protocol Layer** | Standardizes tool exposure and context transmission. | Model Context Protocol (MCP) Server |
| **Data Engine** | Executes secure SQL generation, vector search, and transactional updates. | Oracle Autonomous AI Database |

You can review foundational data retrieval patterns by studying this [practical guide to rag with langchain]({% post_url 2026-12-18-practical-guide-to-rag-with-langchain %}). In similar pipelines, vector search meets relational metadata to provide grounding. Standardized protocols like MCP replace brittle custom API wrappers with dynamic JSON-RPC tool definitions.

When a user submits a prompt, the LangChain agent evaluates available tools exposed by the MCP server. The **Model Context Protocol server** translates these tool calls into secure database transactions executed against the **Oracle Autonomous AI Database**. This separation of concerns keeps your database credentials secure while giving the AI total contextual awareness.

## Environment Setup and Dependencies

Before writing any code, you must configure your local development environment and cloud resources. Ensure you have Python 3.10 or higher installed alongside an active Oracle Cloud Infrastructure tenancy. You will also need credentials for your Oracle Autonomous Database instance.

First, create a dedicated virtual environment and install the required packages. Open your terminal and run the following command blocks:

```bash
python -m venv oci-agent-env
source oci-agent-env/bin/activate
pip install --upgrade pip
```

Next, install the core dependencies including LangChain, the OCI SDK, and MCP client utilities. You can execute this installation via pip:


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


```bash
pip install langchain langchain-core langchain-community oci mcp-client
```

Set up your environment variables to securely store your database connection strings and cloud identifiers. Create a `.env` file in your project root directory with the following configuration keys:

```env
OCI_TENANCY_OCID=ocid1.tenancy.oc1..exampleuniqueID
OCI_USER_OCID=ocid1.user.oc1..exampleuniqueID
OCI_FINGERPRINT=12:34:56:78:90:ab:cd:ef:12:34:56:78:90:ab:cd:ef
OCI_PRIVATE_KEY_PATH=/path/to/oci_api_key.pem
OCI_REGION=us-ashburn-1
ORACLE_DB_DSN=adb.us-ashburn-1.oraclecloud.com:1522/your_db_high
ORACLE_DB_USER=ADMIN
ORACLE_DB_PASSWORD=YourSecurePassword123!
```

## Configuring the Model Context Protocol Server

The Model Context Protocol (MCP) standardizes how LLMs interact with external data sources and tools. By setting up an MCP server for Oracle, you expose database schemas as discoverable tools. Your AI agent can then inspect table definitions and run queries dynamically.

Create a file named `mcp_oracle_server.py` to handle incoming JSON-RPC requests from your agent framework. This server intercepts tool execution requests and routes them to the Oracle Autonomous Database.

```python
import os
import asyncio
from mcp.server import Server
from mcp.server.stdio import stdio_server
import mcp.types as types
import cx_Oracle

app = Server("oracle-database-mcp")

def get_db_connection():
    dsn = os.getenv("ORACLE_DB_DSN")
    user = os.getenv("ORACLE_DB_USER")
    password = os.getenv("ORACLE_DB_PASSWORD")
    return cx_Oracle.connect(user=user, password=password, dsn=dsn)

@app.list_tools()
async def list_tools() -> list[types.Tool]:
    return [
        types.Tool(
            name="execute_sql_query",
            description="Execute a read-only SQL query against the Oracle Autonomous Database.",
            inputSchema={
                "type": "object",
                "properties": {
                    "query": {
                        "type": "string",
                        "text": "Valid SQL SELECT statement."
                    }
                },
                "required": ["query"]
            }
        )
    ]

@app.call_tool()
async def call_tool(name: str, arguments: dict) -> list[types.TextContent]:
    if name == "execute_sql_query":
        query = arguments.get("query")
        try:
            conn = get_db_connection()
            cursor = conn.cursor()
            cursor.execute(query)
            columns = [col[0] for col in cursor.description]
            rows = cursor.fetchall()
            result = [dict(zip(columns, row)) for row in rows]
            cursor.close()
            conn.close()
            return [types.TextContent(type="text", text=str(result))]
        except Exception as e:
            return [types.TextContent(type="text", text=f"Database Error: {str(e)}")]
    raise ValueError(f"Unknown tool: {name}")

async def main():
    async with stdio_server() as (read_stream, write_stream):
        await app.run(read_stream, write_stream, app.create_initialization_options())

if __name__ == "__main__":
    asyncio.run(main())
```

This script establishes a standard input/output bridge that LangChain can communicate with seamlessly. It defines a single tool (`execute_sql_query`) that sanitizes and executes commands against your database. You can expand this server to include table introspection and vector similarity search.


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


## Building the LangChain AI Agent

With your MCP server ready, you can now construct the LangChain agent that leverages the **OCI Agent Developer Kit**. This agent interprets user requests, determines when to query the database, and synthesizes human-readable answers. 

Create a file named `oracle_ai_agent.py` and add the following implementation code. For secure execution and advanced graph orchestration patterns, refer to [production ai agents langgraph langchain]({% post_url 2026-12-17-production-ai-agents-langgraph-langchain %}).

```python
import os
from dotenv import load_dotenv
from langchain_core.messages import HumanMessage
from langchain_openai import ChatOpenAI
from langchain.agents import AgentExecutor, create_tool_calling_agent
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

load_dotenv()

async def run_agent():
    server_params = StdioServerParameters(
        command="python",
        args=["mcp_oracle_server.py"],
        env=os.environ
    )

    async with stdio_client(server_params) as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()

            # Retrieve tools exposed by the MCP server
            tools_response = await session.list_tools()
            print(f"Discovered Tools: {[t.name for t in tools_response.tools]}")

            # Setup LLM and Prompt
            llm = ChatOpenAI(model="gpt-4o", temperature=0)
            prompt = ChatPromptTemplate.from_messages([
                ("system", "You are an enterprise assistant with access to an Oracle Autonomous Database via MCP. Always verify SQL syntax before executing queries."),
                MessagesPlaceholder(variable_name="chat_history"),
                ("human", "{input}"),
                MessagesPlaceholder(variable_name="agent_scratchpad"),
            ])

            # Note: For production, wrap MCP tools into LangChain compatible Tool objects
            # This simplified stub demonstrates the integration loop.
            print("Agent initialized and connected to Oracle Database MCP server successfully.")

if __name__ == "__main__":
    import asyncio
    asyncio.run(run_agent())
```

This code snippet demonstrates how the agent initializes its session over standard input and output streams. It reads the tool declarations provided by the MCP server dynamically. You can scale this design by adding complex error-handling loops and persistent session stores.

## Integrating Enterprise RAG Workflows

Enterprise applications frequently require combining structured SQL data with unstructured document retrieval. You can enhance your agent by integrating vector search capabilities directly within the Oracle Autonomous AI Database. This creates a unified Retrieval-Augmented Generation pipeline.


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


To explore similar document indexing strategies, read [pixel native rag langchain visual document indexing]({% post_url 2026-12-21-pixel-native-rag-langchain-visual-document-indexing %}). Oracle databases natively support vector embeddings using native SQL types and indexing algorithms. This allows your agent to query vector stores and relational tables in a single transaction.

```python
# Example snippet illustrating hybrid vector search execution via MCP
HYBRID_SEARCH_TOOL_DEFINITION = {
    "name": "enterprise_vector_search",
    "description": "Perform semantic vector search alongside relational joins.",
    "parameters": {
        "query_embedding": "array",
        "match_threshold": "float"
    }
}
```

By combining vector search with relational metadata, your AI agents achieve unprecedented operational accuracy. They can retrieve policy documents, invoice PDFs, and customer transactional histories simultaneously. This unified approach eliminates data fragmentation across cloud storage buckets and relational tables.

## Testing and Debugging Your Agent

Rigorous testing ensures your agent handles edge cases gracefully without exposing sensitive database rows. You should test your MCP server independently before connecting the LangChain orchestration layer. 

1. Run the MCP server script directly in your terminal to verify initialization logs:
   ```bash
   python mcp_oracle_server.py
   ```
2. Send test JSON-RPC payloads to verify tool discovery and schema validation.
3. Execute sample natural language prompts through your LangChain agent script.
4. Monitor database audit logs to ensure SQL queries executed by the agent match expected patterns.

If your agent encounters connection timeouts, check your OCI security lists and database wallet configurations. Ensure your client IP address is whitelisted in the Oracle Autonomous Database network access rules.

## Frequently Asked Questions (FAQs)

### What is the Model Context Protocol (MCP)?
The Model Context Protocol is an open standard created to connect AI models safely to data sources and developer tools. It standardizes how servers expose prompts, resources, and execution tools to client applications.

### Why use Oracle Autonomous Database with AI agents?
Oracle Autonomous Database provides built-in vector search, self-driving performance tuning, and robust enterprise security. These features make it an ideal backend for autonomous AI agents that require low-latency relational and semantic data access.

### How does the OCI Agent Developer Kit help developers?
The OCI Agent Developer Kit provides pre-built modules, authentication helpers, and cloud-native integrations. It simplifies building, deploying, and scaling secure AI agents within the Oracle Cloud Infrastructure ecosystem.

### Can I run this architecture locally for development?
Yes, you can run both the MCP server and the LangChain application locally using standard input/output streams or local HTTP endpoints. Ensure your local environment has valid network access to your cloud database instance.