# AWS Integration Plan for RAG Chatbot

This document outlines the architecture and steps to integrate the custom Python logic (Ingestion & Runtime) into AWS using the **AWS Serverless Application Model (SAM)**.

## 1. The "Glue" Components
We won't just upload code; we need specific AWS services to trigger and connect them:

*   **Runtime (Chatbot):** Uses **API Gateway** to expose the `orchestrator` Lambda as a public HTTP URL for the frontend.
*   **Ingestion (ETL):** Uses **AWS Step Functions**. Since `fetcher` → `chunker` → `embedder` → `indexer` is a strict sequence, Step Functions will orchestrate this workflow, handling data passing and state.
*   **Dependencies:** Uses a **Lambda Layer** containing `openai`, `opensearchpy`, and `requests-aws4auth`. This avoids zipping these heavy libraries into every single function, keeping deployments fast.

---

## 2. Implementation Steps

### Step A: Package Dependencies (The Layer)
Your Lambdas rely on external libraries. In AWS, we put these in a "Layer".
1.  Create a folder named `python` inside a new directory `dependencies`.
2.  Run: `pip install openai opensearchpy requests-aws4auth -t dependencies/python`
3.  Zip the `dependencies` folder (SAM handles this during build).

### Step B: Define Infrastructure (template.yaml)
Create a file named `template.yaml` in your root folder. This file tells AWS how to create the environment.

**SAM Template (`template.yaml`):**

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: RAG Chatbot Custom Architecture

Globals:
  Function:
    Timeout: 300
    Runtime: python3.11
    Architectures:
      - x86_64
    Environment:
      Variables:
        OPENAI_API_KEY: !Ref OpenAIKey
        OPENSEARCH_HOST: !Ref OpenSearchEndpoint
        INDEX_NAME: "tour-packages-index"
    Layers:
      - !Ref SharedDependencyLayer

Parameters:
  OpenAIKey:
    Type: String
    Description: OpenAI API Key
    NoEcho: true
  OpenSearchEndpoint:
    Type: String
    Description: OpenSearch Domain Endpoint (without https://)

Resources:
  # --- 1. SHARED LAYER ---
  SharedDependencyLayer:
    Type: AWS::Serverless::LayerVersion
    Properties:
      LayerName: rag-dependencies
      Description: OpenAI and OpenSearch libraries
      ContentUri: ./dependencies/  # Point to folder with 'python/' subfolder
      CompatibleRuntimes:
        - python3.11

  # --- 2. RUNTIME (CHATBOT) ---
  OrchestratorFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: RagChatBot/tour-chatbot/lambdas/runtime/orchestrator/
      Handler: lambda_function.lambda_handler
      Events:
        ChatAPI:
          Type: HttpApi # Creates an API Gateway URL
          Properties:
            Path: /chat
            Method: post
      Policies:
        - OpenSearchHttpPostPolicy: 
            DomainName: !Ref OpenSearchEndpoint

  # --- 3. INGESTION (ETL) ---
  FetcherFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: RagChatBot/tour-chatbot/lambdas/ingestion/fetcher/
      Handler: lambda_function.lambda_handler
      Policies:
        - OpenSearchHttpPostPolicy: 
            DomainName: !Ref OpenSearchEndpoint

  ChunkerFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: RagChatBot/tour-chatbot/lambdas/ingestion/chunker/
      Handler: lambda_function.lambda_handler

  EmbedderFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: RagChatBot/tour-chatbot/lambdas/ingestion/embedder/
      Handler: lambda_function.lambda_handler

  IndexerFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: RagChatBot/tour-chatbot/lambdas/ingestion/indexer/
      Handler: lambda_function.lambda_handler
      Policies:
        - OpenSearchHttpPostPolicy: 
            DomainName: !Ref OpenSearchEndpoint

  # --- 4. WORKFLOW (STEP FUNCTIONS) ---
  IngestionStateMachine:
    Type: AWS::Serverless::StateMachine
    Properties:
      Definition:
        StartAt: FetchData
        States:
          FetchData:
            Type: Task
            Resource: !GetAtt FetcherFunction.Arn
            Next: ChunkData
          ChunkData:
            Type: Task
            Resource: !GetAtt ChunkerFunction.Arn
            Next: EmbedData
          EmbedData:
            Type: Task
            Resource: !GetAtt EmbedderFunction.Arn
            Next: IndexData
          IndexData:
            Type: Task
            Resource: !GetAtt IndexerFunction.Arn
            End: true
      Policies:
        - LambdaInvokePolicy:
            FunctionName: !Ref FetcherFunction
        - LambdaInvokePolicy:
            FunctionName: !Ref ChunkerFunction
        - LambdaInvokePolicy:
            FunctionName: !Ref EmbedderFunction
        - LambdaInvokePolicy:
            FunctionName: !Ref IndexerFunction

Outputs:
  ChatApiUrl:
    Description: "API Gateway endpoint URL for Chatbot"
    Value: !Sub "https://${ServerlessHttpApi}.execute-api.${AWS::Region}.amazonaws.com/chat"
```

## 3. How to Deploy

1.  **Install AWS SAM CLI:** Ensure you have the AWS SAM CLI installed on your machine.
2.  **Prepare Dependencies:**
    Run the following commands in your project root to prepare the layer:
    ```bash
    mkdir -p dependencies/python
    pip install openai opensearchpy requests-aws4auth -t dependencies/python
    ```
3.  **Build:**
    Compiles the template and prepares the code.
    ```bash
    sam build
    ```
4.  **Deploy:**
    Uploads your application to AWS.
    ```bash
    sam deploy --guided
    ```
    *   **Prompts:** It will ask you for `OpenAIKey` and `OpenSearchEndpoint`.
    *   **Roles:** It will create the necessary IAM roles automatically.
    *   **Result:** It will output your `ChatApiUrl`.

## 4. How the pieces talk

1.  **Frontend/User** sends a POST request to the **API Gateway URL** (Output from the deploy command).
2.  **API Gateway** triggers the `OrchestratorFunction`.
3.  `OrchestratorFunction` calls OpenAI and OpenSearch using the libraries from the **Layer**.
4.  **To Update Data:** You navigate to the **AWS Console -> Step Functions -> `IngestionStateMachine`** and click **"Start Execution"**. This triggers the ETL chain: `Fetcher` -> `Chunker` -> `Embedder` -> `Indexer`.

## Missing Piece: OpenSearch
The template above *assumes* you already have an OpenSearch Domain running.
*   **Production Tip:** Create the OpenSearch domain separately (via the AWS Console or a separate Terraform file). Creating an OpenSearch domain can take ~45 minutes, so it is better to manage its lifecycle independently from your application code deployments.
