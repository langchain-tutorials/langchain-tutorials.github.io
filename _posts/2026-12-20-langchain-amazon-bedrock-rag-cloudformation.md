---
title: "Build Enterprise RAG with LangChain and Amazon Bedrock Knowledge Bases"
description: "Master enterprise AI development by building a custom RAG application using LangChain and Amazon Bedrock Knowledge Bases in this expert tutorial."
author_profile: true
read_time: true
comments: true
share: true
related: true
toc: true 
toc_sticky: true 
toc_icon: "list-ul"
tags: ["LangChain", "AWS", "RAG", "Python", "CloudFormation"]
featured: false
image: '/assets/images/langchain-amazon-bedrock-rag-cloudformation.webp'
---
## Scale RAG with AWS Bedrock

Building production-grade Retrieval-Augmented Generation (RAG) systems often bogs down developers in maintaining vector databases, chunking strategies, and embedding pipelines. By leveraging **Amazon Bedrock Knowledge Bases**, you delegate the heavy lifting of document ingestion, vectorization, and retrieval orchestration to a fully managed AWS service. When combined with modern orchestration tools like LangChain, you can rapidly build a resilient, serverless RAG application that scales effortlessly. If you have previously experimented with local vector stores as outlined in our [Practical Guide to RAG with LangChain]({% post_url 2026-12-18-practical-guide-to-rag-with-langchain %}), migrating to managed AWS infrastructure drastically simplifies your production architecture.

You will learn how to architect, provision via **AWS CloudFormation RAG** patterns, and query a production-ready enterprise RAG pipeline. We will use the **Amazon Titan embeddings** model to vectorize documents stored securely in Amazon S3. Finally, we will wire up **LangChain AWS integration** to query your **Bedrock vector store** and generate contextually accurate answers using foundation models on AWS.

## Architecture of a Serverless RAG Application

A robust enterprise RAG setup relies on decoupled ingestion and retrieval phases to ensure high availability and low operational overhead. In this architecture, documents land in an S3 bucket, trigger an automated **Amazon Bedrock Knowledge Bases** sync, and get indexed into an underlying vector store. Your runtime application then queries this knowledge base via **LangChain retrieval QA** patterns to fetch relevant chunks before passing them to the LLM.

The following table breaks down the core components of our enterprise architecture and their respective responsibilities.

| Component | Technology | Primary Responsibility |
| :--- | :--- | :--- |
| **Data Lake / Source** | Amazon S3 | Stores raw enterprise documents (PDFs, TXT, CSV) securely. |
| **Embedding Engine** | Amazon Titan Embeddings G1 - Text | Converts text chunks into high-dimensional vector representations. |
| **Vector Index** | Amazon OpenSearch Serverless | Manages and indexes vector embeddings for lightning-fast similarity search. |
| **Orchestration** | LangChain / AWS SDK (Boto3) | Bridges application logic with the managed knowledge base retriever. |
| **Generation LLM** | Anthropic Claude 3 Sonnet (via Bedrock) | Generates natural language responses based on retrieved context. |

Understanding this flow allows you to diagnose bottlenecks quickly when scaling your **serverless RAG application**. Next, let's look at how to provision this underlying infrastructure automatically.

## Provisioning Infrastructure with AWS CloudFormation

Deploying AWS resources manually introduces configuration drift and human error across development environments. To avoid this, we define our infrastructure using an automated **AWS CloudFormation RAG** template that provisions the S3 bucket, IAM roles, and OpenSearch Serverless collection. 

Save the following YAML snippet as `cloudformation-rag-stack.yaml` in your local directory. This template sets up the secure data sink required for your **Amazon Bedrock Knowledge Bases**.

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'CloudFormation template for Enterprise RAG with Amazon Bedrock Knowledge Bases'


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


Resources:
  RAGSourceBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: AES256
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true

  BedrockExecutionRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: bedrock.amazonaws.com
            Action: sts:AssumeRole
      Policies:
        - PolicyName: BedrockKnowledgeBaseS3AndModelAccess
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action:
                  - s3:GetObject
                  - s3:ListBucket
                Resource:
                  - !GetAtt RAGSourceBucket.Arn
                  - !Sub '${RAGSourceBucket.Arn}/*'
              - Effect: Allow
                Action:
                  - bedrock:InvokeModel
                Resource: '*'

Outputs:
  BucketName:
    Description: 'S3 Bucket for RAG Source Documents'
    Value: !Ref RAGSourceBucket
  BedrockRoleArn:
    Description: 'IAM Role ARN for Bedrock Knowledge Base'
    Value: !GetAtt BedrockExecutionRole.Arn
```

Deploy this stack using the AWS CLI with a simple command in your terminal. Ensure your AWS credentials have permissions to create IAM roles and S3 buckets.

```bash
aws cloudformation create-stack \
  --stack-name enterprise-rag-infrastructure \
  --template-body file://cloudformation-rag-stack.yaml \
  --capabilities CAPABILITY_NAMED_IAM
```

Once the stack status reaches `CREATE_COMPLETE`, you are ready to ingest your enterprise documents. Upload sample policy documents or technical manuals into your new S3 bucket. If you are building multi-agent systems alongside this setup, you can also reference our tutorial on how to [Build Multi-Agent AI System LangChain LangGraph]({% post_url 2026-12-15-build-multi-agent-ai-system-langchain-langgraph %}) for advanced orchestration patterns.

## Configuring Amazon Bedrock Knowledge Bases

With your S3 bucket populated and IAM permissions in place, you configure the Knowledge Base directly through the AWS Console or the Bedrock API. You will select **Amazon Titan Embeddings** as your embedding model to convert your documents into mathematical vectors. Amazon Bedrock automatically chunks your files, embeds them, and synchronizes them with the vector database.

During configuration, ensure you specify a chunking strategy that matches your document types, such as fixed-size chunking with overlap. This automation removes the need for you to write custom Python chunking scripts using LangChain's `RecursiveCharacterTextSplitter`. AWS manages the continuous synchronization between S3 updates and the **Bedrock vector store**.

Once the knowledge base creation completes, AWS assigns a unique `KnowledgeBaseId`. You will use this identifier in your Python application to fetch retrieved chunks dynamically. For teams exploring alternative graph-based data retrieval approaches, comparing this against a [Knowledge Graph RAG with LangChain Neo4j]({% post_url 2026-12-19-knowledge-graph-rag-langchain-neo4j %}) architecture can highlight trade-offs in structural complexity versus vector similarity.

## Integrating LangChain with Amazon Bedrock Knowledge Bases

Now that your managed knowledge base is operational, we can write the Python code to query it using LangChain. We will use the official **LangChain AWS integration** package (`langchain-aws`) to communicate natively with Bedrock endpoints. This ensures secure IAM authentication without managing long-lived API keys.

First, install the required Python dependencies in your virtual environment. We pin the packages to ensure compatibility with modern LangChain execution patterns.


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
pip install boto3 langchain langchain-aws pydantic
```

Next, create a Python script named `rag_app.py` and paste the following code. This script initializes the Bedrock knowledge base retriever and sets up a conversational retrieval chain.

{% raw %}
```python
import os
import boto3
from langchain_aws import AmazonKnowledgeBasesRetriever, ChatBedrock
from langchain.chains import create_retrieval_chain
from langchain.chains.combine_documents import create_stuff_documents_chain
from langchain_core.prompts import ChatPromptTemplate

# Configure your AWS Region and Knowledge Base ID
AWS_REGION = os.getenv("AWS_REGION", "us-east-1")
KNOWLEDGE_BASE_ID = os.getenv("KNOWLEDGE_BASE_ID", "YOUR_KNOWLEDGE_BASE_ID_HERE")

def initialize_rag_application():
    """Initializes the Bedrock Knowledge Base retriever and Claude LLM via LangChain."""

    # Initialize the Bedrock Knowledge Bases Retriever
    retriever = AmazonKnowledgeBasesRetriever(
        knowledge_base_id=KNOWLEDGE_BASE_ID,
        retrieval_config={
            "vectorSearchConfiguration": {
                "numberOfResults": 4
            }
        },
        region_name=AWS_REGION
    )

    # Initialize the Anthropic Claude 3 Sonnet model via Amazon Bedrock
    llm = ChatBedrock(
        model_id="anthropic.claude-3-sonnet-20240229-v1:0",
        region_name=AWS_REGION,
        model_kwargs={"temperature": 0.1, "max_tokens": 500}
    )

    # Define a custom prompt template for enterprise responses
    system_prompt = (
        "You are an expert enterprise assistant. Use the following "
        "retrieved context to answer the user's question accurately. "
        "If you do not know the answer based on the context, state "
        "clearly that you do not know.\n\n"
        "Context:\n{context}"
    )

    prompt = ChatPromptTemplate.from_messages([
        ("system", system_prompt),
        ("human", "{input}"),
    ])

    # Construct the modern LangChain retrieval chain
    question_answer_chain = create_stuff_documents_chain(llm, prompt)
    rag_chain = create_retrieval_chain(retriever, question_answer_chain)

    return rag_chain

if __name__ == "__main__":
    if KNOWLEDGE_BASE_ID == "YOUR_KNOWLEDGE_BASE_ID_HERE":
        print("Please set your KNOWLEDGE_BASE_ID environment variable.")
    else:
        app = initialize_rag_application()
        query = "What is our company policy regarding remote work stipends?"
        response = app.invoke({"input": query})

        print("\n--- AI Response ---")
        print(response["answer"])

        print("\n--- Retrieved Source Documents ---")
        for idx, doc in enumerate(response["context"]):
            print(f"Source {idx + 1}: {doc.metadata.get('location', 'S3')}")
```
{% endraw %}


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


Run your script by exporting your knowledge base ID and AWS credentials in your shell.

```bash
export KNOWLEDGE_BASE_ID="AB12C3D4EF"
export AWS_REGION="us-east-1"
python rag_app.py
```

This code snippet leverages the **LangChain retrieval QA** design pattern under the hood while offloading the vector database lookup to Amazon Bedrock. If you are building security-conscious agentic workflows that require container isolation or sandboxing, you should also review our guide on [LangChain Container Escape AI Agents]({% post_url 2026-12-16-langchain-container-escape-ai-agents %}).

## Optimizing Retrieval Performance and Security

Deploying a prototype is only half the battle; enterprise applications demand strict adherence to security boundaries and high retrieval relevance. When tuning your **Amazon Bedrock Knowledge Bases**, consider implementing metadata filtering to partition documents by department, project, or classification level. This prevents sensitive HR documents from leaking into engineering queries during similarity searches.

Additionally, evaluate your chunking configuration regularly based on user feedback and latency metrics. While smaller chunks improve precision for factual lookups, larger chunks preserve necessary narrative context for complex technical summaries. Monitor your embedding token consumption and vector store latency through AWS CloudWatch dashboards to catch performance degradation early.

## Frequently Asked Questions (FAQs)

### How do I update documents in my Amazon Bedrock Knowledge Base?
You simply upload, update, or delete files within your designated Amazon S3 source bucket. Afterward, you trigger an ingestion job via the AWS Console, AWS CLI, or an automated Lambda function to synchronize the vector index.

### Can I use embedding models other than Amazon Titan?
Yes, Amazon Bedrock supports alternative embedding models depending on regional availability and your specific semantic requirements. You can configure alternative models when setting up the knowledge base data source configuration.

### How does LangChain integrate with Bedrock Knowledge Bases?
LangChain provides the `AmazonKnowledgeBasesRetriever` class inside the `langchain-aws` package. This retriever queries the Bedrock Knowledge Bases API directly and converts the returned semantic chunks into standard LangChain `Document` objects.

### Is OpenSearch Serverless required for Bedrock Knowledge Bases?
Amazon Bedrock manages the underlying vector store configuration during knowledge base creation. OpenSearch Serverless is the default and recommended vector store, providing automated scaling without requiring manual cluster management.