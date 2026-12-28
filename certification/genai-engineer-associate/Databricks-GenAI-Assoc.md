Q1: 

A Generative Al Engineer has created a RAG application to look up answers to questions about a series of fantasy novels that are being asked on the author’s web forum. The fantasy novel texts are chunked and embedded into a vector store with metadata (page number, chapter number, book title), retrieved with the user’s query, and provided to an LLM for response generation. The Generative AI Engineer used their intuition to pick the chunking strategy and associated configurations but now wants to more methodically choose the best values.
Which TWO strategies should the Generative AI Engineer take to optimize their chunking strategy and parameters? (Choose two.)

A. Change embedding models and compare performance.
B. Add a classifier for user queries that predicts which book will best contain the answer. Use this to filter retrieval.
C. Choose an appropriate evaluation metric (such as recall or NDCG) and experiment with changes in the chunking strategy, such as splitting chunks by paragraphs or chapters. Choose the strategy that gives the best performance metric.
D. Pass known questions and best answers to an LLM and instruct the LLM to provide the best token count. Use a summary statistic (mean, median, etc.) of the best token counts to choose chunk size.
E. Create an LLM-as-a-judge metric to evaluate how well previous questions are answered by the most appropriate chunk. Optimize the chunking parameters based upon the values of the metric.

Ans: CE

---

Q2:

A Generative AI Engineer is designing a RAG application for answering user questions on technical regulations as they learn a new sport.
What are the steps needed to build this RAG application and deploy it?

A. Ingest documents from a source –> Index the documents and saves to Vector Search –> User submits queries against an LLM –> LLM retrieves relevant documents –> Evaluate model –> LLM generates a response –> Deploy it using Model Serving
B. Ingest documents from a source –> Index the documents and save to Vector Search –> User submits queries against an LLM –> LLM retrieves relevant documents –> LLM generates a response -> Evaluate model –> Deploy it using Model Serving
C. Ingest documents from a source –> Index the documents and save to Vector Search –> Evaluate model –> Deploy it using Model Serving
D. User submits queries against an LLM –> Ingest documents from a source –> Index the documents and save to Vector Search –> LLM retrieves relevant documents –> LLM generates a response –> Evaluate model –> Deploy it using Model Serving

Ans: B

---

Q3:

A Generative AI Engineer just deployed an LLM application at a digital marketing company that assists with answering customer service inquiries.
Which metric should they monitor for their customer service LLM application in production?

A. Number of customer inquiries processed per unit of time
B. Energy usage per query
C. Final perplexity scores for the training of the model
D. HuggingFace Leaderboard values for the base LLM

Ans: A

---

Q4:

A Generative AI Engineer is building a Generative AI system that suggests the best matched employee team member to newly scoped projects. The team member is selected from a very large team. The match should be based upon project date availability and how well their employee profile matches the project scope. Both the employee profile and project scope are unstructured text.
How should the Generative Al Engineer architect their system?

A. Create a tool for finding available team members given project dates. Embed all project scopes into a vector store, perform a retrieval using team member profiles to find the best team member.
B. Create a tool for finding team member availability given project dates, and another tool that uses an LLM to extract keywords from project scopes. Iterate through available team members’ profiles and perform keyword matching to find the best available team member.
C. Create a tool to find available team members given project dates. Create a second tool that can calculate a similarity score for a combination of team member profile and the project scope. Iterate through the team members and rank by best score to select a team member.
D. Create a tool for finding available team members given project dates. Embed team profiles into a vector store and use the project scope and filtering to perform retrieval to find the available best matched team members.

Ans: D

---
Q5:

A Generative AI Engineer is designing an LLM-powered live sports commentary platform. The platform provides real-time updates and LLM-generated analyses for any users who would like to have live summaries, rather than reading a series of potentially outdated news articles.
Which tool below will give the platform access to real-time data for generating game analyses based on the latest game scores?

A. DatabricksIQ
B. Foundation Model APIs
C. Feature Serving
D. AutoML

Ans: C

---

Q6:

A Generative AI Engineer has a provisioned throughput model serving endpoint as part of a RAG application and would like to monitor the serving endpoint’s incoming requests and outgoing responses. The current approach is to include a micro-service in between the endpoint and the user interface to write logs to a remote server.
Which Databricks feature should they use instead which will perform the same task?

A. Vector Search
B. Lakeview
C. DBSQL
D. Inference Tables

Ans: D

---

Q7:

A Generative Al Engineer is tasked with improving the RAG quality by addressing its inflammatory outputs.
Which action would be most effective in mitigating the problem of offensive text outputs?

A. Increase the frequency of upstream data updates
B. Inform the user of the expected RAG behavior
C. Restrict access to the data sources to a limited number of users
D. Curate upstream data properly that includes manual review before it is fed into the RAG system

Ans: D

---

Q8: 

A Generative Al Engineer is creating an LLM-based application. The documents for its retriever have been chunked to a maximum of 512 tokens each. The Generative Al Engineer knows that cost and latency are more important than quality for this application. They have several context length levels to choose from.
Which will fulfill their need?

A. context length 514; smallest model is 0.44GB and embedding dimension 768
B. context length 2048: smallest model is 11GB and embedding dimension 2560
C. context length 32768: smallest model is 14GB and embedding dimension 4096
D. context length 512: smallest model is 0.13GB and embedding dimension 384

Ans: D

---

Q9:

A small and cost-conscious startup in the cancer research field wants to build a RAG application using Foundation Model APIs.
Which strategy would allow the startup to build a good-quality RAG application while being cost-conscious and able to cater to customer needs?

A. Limit the number of relevant documents available for the RAG application to retrieve from
B. Pick a smaller LLM that is domain-specific
C. Limit the number of queries a customer can send per day
D. Use the largest LLM possible because that gives the best performance for any general queries

Ans: B

---

Q10:

A Generative Al Engineer is responsible for developing a chatbot to enable their company’s internal HelpDesk Call Center team to more quickly find related tickets and provide resolution. While creating the GenAI application work breakdown tasks for this project, they realize they need to start planning which data sources (either Unity Catalog volume or Delta table) they could choose for this application. They have collected several candidate data sources for consideration:
call_rep_history: a Delta table with primary keys representative_id, call_id. This table is maintained to calculate representatives’ call resolution from fields call_duration and call start_time.
transcript Volume: a Unity Catalog Volume of all recordings as a *.wav files, but also a text transcript as *.txt files.
call_cust_history: a Delta table with primary keys customer_id, cal1_id. This table is maintained to calculate how much internal customers use the HelpDesk to make sure that the charge back model is consistent with actual service use.
call_detail: a Delta table that includes a snapshot of all call details updated hourly. It includes root_cause and resolution fields, but those fields may be empty for calls that are still active.
maintenance_schedule – a Delta table that includes a listing of both HelpDesk application outages as well as planned upcoming maintenance downtimes.
They need sources that could add context to best identify ticket root cause and resolution.
Which TWO sources do that? (Choose two.)

A. call_cust_history
B. maintenance_schedule
C. call_rep_history
D. call_detail
E. transcript Volume

Ans: DE

---

Q11:

A Generative AI Engineer creates a custom LLM judge with make_judge(). Its instructions read: "Decide whether {{ answer }} cites a policy section that actually addresses {{ question }}." Creating the judge fails with a validation error before any trace is scored.
Which change fixes the judge while keeping the same check?

a) Rename the variables to {{ response }} and {{ request }} throughout
b) Replace {{ answer }} with {{ outputs }} and {{ question }} with {{ inputs }}
c) Add answer and question columns to the evaluation dataset for both variables
d) Register the instructions in the Prompt Registry first and then pass them to the judge with load_prompt()

Ans: B

---

Q12:

A Generative AI Engineer is choosing the LLM for an agent that plans multi-step tasks, calls Unity Catalog functions as tools and feeds each tool result into the next step. Users accept answers that take several seconds, all traffic is in English, and early tests show weaker models picking the wrong tool or inventing argument values.
Which TWO attributes should carry the most weight when selecting the model?
(Choose two.)

a) The lowest latency per request, so that each tool call returns as quickly as possible
b) Reliable support for tool calling with structured, schema-valid arguments
c) Coverage of many languages for future regions
d) The highest embedding dimension available, so that tool descriptions are matched more precisely
e) Strong multi-step reasoning and instruction following, so that plans use each tool result correctly

Ans: BE

---

Q13:

A Generative AI Engineer has deployed a customer-support agent in production that retrieves product documentation and generates responses. SMEs have been reviewing agent responses and providing feedback through a web interface that captures ratings of 1-5 stars and written comments. The engineer needs to systematically collect this feedback and use it to create an evaluation dataset that can be used to compare future agent versions against the current baseline performance.

A.  Log the SME ratings and comments directly to a Delta table with the corresponding user queries and agent responses, then use MLflow to create an evaluation dataset from this table and register it for future agent evaluations.
B.  Use Unity Catalog to create a view that filters only 5-star-rated interactions, then register this view as the evaluation dataset to benchmark all future agent versions.
C.  Use the customer review app to collect SME feedback, then directly deploy the highest-rated responses as the new agent baseline without storing them as a formal evaluation dataset.
D.  Export only the written SME comments to a text file and manually score them using a custom script, then use the script's output as the evaluation dataset for future agent comparisons.

Ans: A

---
Q14:

A Generative Al Engineer at an automotive company would like to build a question-answering chatbot for customers to inquire about their vehicles. They have a database containing various documents of different vehicle makes, their hardware parts, and common maintenance information.

A. Embedding model 
B. Invite users to submit long, rather than concise, questions
C. Response-generating LLM
D. Vector database

Ans: B

---

Q15:

A Generative Al Engineer is tasked with developing an application that is based on an open source large language model (LLM). They need a foundation LLM with a large context window.

A. DistilBERT
B. MPT-30B
C. DBRX
D. Llama2-70B

Ans: C

---

Q16:

A Generative AI Engineer is building a RAG application that will rely on context retrieved from source documents that are currently in PDF format. These PDFs can contain both text and images. They want to develop a solution using the least amount of lines of code.
Which Python package should be used to extract the text from the source documents?

A. flask
B. beautifulsoup
C. unstructured
D. numpy

Ans: C

---

Q17:

A Generative AI Engineer at a legal firm is designing a RAG system to analyze historical legal cases. The system needs to process millions of court opinions and legal documents, already organized by time and topic, to track how interpretations of specific laws have evolved over time. All of these documents are in plain-text.
The engineer needs to choose a chunking method that would most effectively preserve continuity and the temporal nature of the cases. Which method do they choose?

A. Implement sentence level embeddings with each chunk tagged with the time to enable metadata filtering.
B. Implement a hierarchical tree structure, like RAPTOR, to group similar legal concepts.
C. Implement paragraph level embeddings with each chunk.
D. Implement windowed summarization with overlapping chunks.

Ans: D

---

Q18:

A Generative AI Engineer is testing a simple prompt template in LangChain using the code below, but is getting an error.
```py
from langchain.chains import LLMChain
from langchain_community.llms import OpenAI
from langchain_core.prompts import PromptTemplate

prompt_template = "Tell me a {adjective} joke"

prompt = PromptTemplate(
	input_variables=["adjective"],
    template=prompt_template
	)

llm = LLMChain(prompt=prompt)
llm.generate([{"adjective": "funny"}])
```
Assuming the API key was properly defined, what change does the Generative AI Engineer need to make to fix their chain?

A. 
```py
prompt_template = "Tell me a {adjective} joke"

prompt = PromptTemplate(
    input_variables=["adjective"],
    template=prompt_template
)

llm = LLMChain(llm=OpenAI(), prompt=prompt)
llm.generate([{"adjective": "funny"}])
```
B.
```py
prompt_template = "Tell me a {adjective} joke"

prompt = PromptTemplate(
    input_variables=["adjective"],
    template=prompt_template,
    llm=OpenAI()
)

llm = LLMChain(prompt=prompt)
llm.generate([{"adjective": "funny"}])
```
C.
```py
prompt_template = "Tell me a {adjective} joke"

prompt = PromptTemplate(
    input_variables=["adjective"],
    template=prompt_template
)

llm = LLMChain(prompt=prompt)
llm.generate("funny")
```
D.
```py
prompt_template = "Tell me a {adjective} joke"

prompt = PromptTemplate(
    input_variables=["adjective"],
    template=prompt_template
)

llm = LLMChain(prompt=prompt.format("funny"))
llm.generate()
```

Ans: A

---

Q19:

A Generative AI Engineer is deploying a customer-facing, fine-tuned LLM on their public website. Given the large investment the company put into fine-tuning this model, and the proprietary nature of the tuning data, they are concerned about model inversion attacks. Which of the following Databricks AI Security Framework (DASF) risk mitigation strategies are most relevant to this use case?

A. Implement AI guardrails to allow users to configure and enforce compliance
B. Leverage Databricks access control lists (ACLs) to configure permissions for accessing models
C. Use secure model features with Databricks Feature Store
D. Apply attribute-based access controls (ABAC) to limit unauthorized access

Ans: A

---

Q20:


A Generative AI Engineer is developing a patient-facing healthcare-focused chatbot. If the patient's question is not a medical emergency, the chatbot should solicit more information from the patient to pass to the doctor' s office and suggest a few relevant pre-approved medical articles for reading. If the patient's question is urgent, direct the patient to calling their local emergency services.

Given the following user input:
"I have been experiencing severe headaches and dizziness for the past two days." Which response is most appropriate for the chatbot to generate?

A. Please call your local emergency services.
B. Headaches can be tough. Hope you feel better soon!
C. Here are a few relevant articles for your browsing. Let me know if you have questions after reading them.
D. Please provide your age, recent activities, and any other symptoms you have noticed along with your headaches and dizziness.

Ans: A

---

Q21: 

A generative AI engineer is deploying an AI agent authored with MLflow's ChatAgent interface for a retail company ' s customer support system on Databricks. The agent must handle thousands of inquiries daily, and the engineer needs to track its performance and quality in real-time to ensure it meets service-level agreements. Which metrics are automatically captured by default and made available for monitoring when the agent is deployed using the Mosaic AI Agent Framework?

A. Quality metrics like correctness and guideline adherence
B. Both operational and quality metrics
C. Operational metrics like request volume, latency, and errors
D. No metrics are automatically captured

Ans: C

---

Q22:

A Generative AI Engineer is building a multi-turn chat app with LangGraph on Databricks. The app must persist chat history-messages, roles, timestamps, and session IDs-for many concurrent users, support SQL queries, and stay governed in Unity Catalog. The engineer also wants ACID guarantees, low-latency reads and writes, and an easy way to sync chat data into Delta tables for analytics and model training.
Which approach fits these requirements?

A. Write each turn from a custom LangGraph node directly into a Delta table with Spark append, then query history via Spark SQL on every request.
B. Use Lakebase with a chat_history table wired to a Postgres-backed LangGraph checkpoint/memory component and enable synchronization from Lakebase into Delta tables.
C. Use a custom in-memory LangGraph state store running on the Databricks cluster driver, and periodically snapshot the state to JSON files in DBFS.
D. Store conversation history in MLflow runs and retrieve it via the MLflow Tracking API inside LangGraph nodes.

Ans: B

---

Q23:

A Generative Al Engineer is creating an LLM system that will retrieve news articles from the year 1918 and related to a user's query and summarize them. The engineer has noticed that the summaries are generated well but often also include an explanation of how the summary was generated, which is undesirable.
Which change could the Generative Al Engineer perform to mitigate this issue?

A. Split the LLM output by newline characters to truncate away the summarization explanation.
B. Tune the chunk size of news articles or experiment with different embedding models.
C. Revisit their document ingestion logic, ensuring that the news articles are being ingested properly.
D. Provide few shot examples of desired output format to the system and/or user prompt.

Ans: D

---

Q24:

A Generative Al Engineer has developed an LLM application to answer questions about internal company policies. The Generative AI Engineer must ensure that the application doesn’t hallucinate or leak confidential data.
Which approach should NOT be used to mitigate hallucination or confidential data leakage?

A.Add guardrails to filter outputs from the LLM before it is shown to the user
B.Fine-tune the model on your data, hoping it will learn what is appropriate and not
C.Limit the data available based on the user’s access level
D.Use a strong system prompt to ensure the model aligns with your needs.

Ans: B

---

Q25:

A Generative Al Engineer interfaces with an LLM with prompt/response behavior that has been trained on customer calls inquiring about product availability. The LLM is designed to output “In Stock” if the product is available or only the term “Out of Stock” if not.
Which prompt will work to allow the engineer to respond to call classification labels correctly?

A.Respond with “In Stock” if the customer asks for a product.
B.You will be given a customer call transcript where the customer asks about product availability. The outputs are either “In Stock” or “Out of Stock”. Format the output in JSON, for example: {“call_id”: “123”, “label”: “In Stock”}.
C.Respond with “Out of Stock” if the customer asks for a product.
D.You will be given a customer call transcript where the customer inquires about product availability. Respond with “In Stock” if the product is available or “Out of Stock” if not.


Ans: D

---

Q26:

A Generative Al Engineer is tasked with developing a RAG application that will help a small internal group of experts at their company answer specific questions, augmented by an internal knowledge base. They want the best possible quality in the answers, and neither latency nor throughput is a huge concern given that the user group is small and they’re willing to wait for the best answer. The topics are sensitive in nature and the data is highly confidential and so, due to regulatory requirements, none of the information is allowed to be transmitted to third parties.
Which model meets all the Generative Al Engineer’s needs in this situation?

A. Dolly 1.5B
B. OpenAI GPT-4
C. BGE-large
D. Llama2-70B

Ans: D

---

Q27: 

A Generative Al Engineer would like an LLM to generate formatted JSON from emails. This will require parsing and extracting the following information: order ID, date, and sender email. Here’s a sample email:
```
Date:
Time:
From:
To:
Subject: 

Hey there,

I have a shipment (order ID is CD34RFT) can you please send me an update?

Thank you,
Anjali
```
They will need to write a prompt that will extract the relevant information in JSON format with the highest level of output accuracy.
Which prompt will do that?

A. You will receive customer emails and need to extract date, sender email, and order ID. You should return the date, sender email, and order ID information in JSON format.
B. You will receive customer emails and need to extract date, sender email, and order ID. Return the extracted information in JSON format.
Here’s an example: {“date”: “April 16, 2024”, “sender_email”: “sarah.lee925@gmail.com”, “order_id”: “RE987D”}
C. You will receive customer emails and need to extract date, sender email, and order ID. Return the extracted information in a human-readable format.
D. You will receive customer emails and need to extract date, sender email, and order IReturn the extracted information in JSON format.

Ans: B

---

Q28:

A Generative AI Engineer has been asked to build an LLM-based question-answering application. The application should take into account new documents that are frequently published. The engineer wants to build this application with the least cost and least development effort and have it operate at the lowest cost possible.
Which combination of chaining components and configuration meets these requirements?

A. For the application a prompt, a retriever, and an LLM are required. The retriever output is inserted into the prompt which is given to the LLM to generate answers.
B. The LLM needs to be frequently with the new documents in order to provide most up-to-date answers.
C. For the question-answering application, prompt engineering and an LLM are required to generate answers.
D. For the application a prompt, an agent and a fine-tuned LLM are required. The agent is used by the LLM to retrieve relevant content that is inserted into the prompt which is given to the LLM to generate answers.

Ans: A


Q29:

A Generative AI Engineer is creating an agent-based LLM system for their favorite monster truck team. The system can answer text based questions about the monster truck team, lookup event dates via an API call, or query tables on the team’s latest standings.
How could the Generative AI Engineer best design these capabilities into their system?

A. Ingest PDF documents about the monster truck team into a vector store and query it in a RAG architecture.
B. Write a system prompt for the agent listing available tools and bundle it into an agent system that runs a number of calls to solve a query.
C. Instruct the LLM to respond with “RAG”, “API”, or “TABLE” depending on the query, then use text parsing and conditional statements to resolve the query.
D. Build a system prompt with all possible event dates and table information in the system prompt. Use a RAG architecture to lookup generic text questions and otherwise leverage the information in the system prompt.

Ans: B

---

Q30:

A Generative AI Engineer has been asked to design an LLM-based application that accomplishes the following business objective: answer employee HR questions using HR PDF documentation.
Which set of high level tasks should the Generative AI Engineer's system perform?

A. Calculate averaged embeddings for each HR document, compare embeddings to user query to find the best document. Pass the best document with the user query into an LLM with a large context window to generate a response to the employee.
B. Use an LLM to summarize HR documentation. Provide summaries of documentation and user query into an LLM with a large context window to generate a response to the user.
C. Create an interaction matrix of historical employee questions and HR documentation. Use ALS to factorize the matrix and create embeddings. Calculate the embeddings of new queries and use them to find the best HR documentation. Use an LLM to generate a response to the employee question based upon the documentation retrieved.
D. Split HR documentation into chunks and embed into a vector store. Use the employee question to retrieve best matched chunks of documentation, and use the LLM to generate a response to the employee based upon the documentation retrieved.

Ans: D 

---

Q31:

Generative AI Engineer at an electronics company just deployed a RAG application for customers to ask questions about products that the company carries. However, they received feedback that the RAG response often returns information about an irrelevant product.
What can the engineer do to improve the relevance of the RAG’s response?

A. Assess the quality of the retrieved context
B. Implement caching for frequently asked questions
C. Use a different LLM to improve the generated response
D. Use a different semantic similarity search algorithm

Ans: A

---

Q32:

A Generative AI Engineer is developing a chatbot designed to assist users with insurance-related queries. The chatbot is built on a large language model (LLM) and is conversational. However, to maintain the chatbot’s focus and to comply with company policy, it must not provide responses to questions about politics. Instead, when presented with political inquiries, the chatbot should respond with a standard message:
“Sorry, I cannot answer that. I am a chatbot that can only answer questions around insurance.”
Which framework type should be implemented to solve this?

A. Safety Guardrail
B. Security Guardrail
C. Contextual Guardrail
D. Compliance Guardrail

Ans: C

---
Q33:

A Generative AI Engineer I using the code below to test setting up a vector store:
```py
from databricks.vector_search.client import VectorSearchClient

vsc = VectorSearchClient()

vsc.create_endpoint(
	name="vector_search_test",
	endpoint_type="STANDARD"
	)
```
Assuming they intend to use Databricks managed embeddings with the default embedding model, what should be the next logical function call?

A. vsc.get_index()
B. vsc.create_delta_sync_index()
C. vsc.create_direct_access_index()
D. vsc.similarity_search()

Ans: B

---

Q34:

A Generative AI Engineer is tasked with deploying an application that takes advantage of a custom MLflow Pyfunc model to return some interim results.
How should they configure the endpoint to pass the secrets and credentials?

A. Use spark.conf.set ()
B. Pass variables using the Databricks Feature Store API
C. Add credentials using environment variables
D. Pass the secrets in plain text

Ans: C

---

Q35:

A Generative AI Engineer wants to build an LLM-based solution to help a restaurant improve its online customer experience with bookings by automatically handling common customer inquiries. The goal of the solution is to minimize escalations to human intervention and phone calls while maintaining a personalized interaction. To design the solution, the Generative AI Engineer needs to define the input data to the LLM and the task it should perform.
Which input/output pair will support their goal?

A. Input: Online chat logs; Output: Group the chat logs by users, followed by summarizing each user’s interactions
B. Input: Online chat logs; Output: Buttons that represent choices for booking details
C. Input: Customer reviews; Output: Classify review sentiment
D. Input: Online chat logs; Output: Cancellation options

Ans: B

---

Q36:

A Generative AI Engineer is developing an LLM application that users can use to generate personalized birthday poems based on their names.
Which technique would be most effective in safeguarding the application, given the potential for malicious user inputs?

A. Implement a safety filter that detects any harmful inputs and ask the LLM to respond that it is unable to assist
B. Reduce the time that the users can interact with the LLM
C. Ask the LLM to remind the user that the input is malicious but continue the conversation with the user
D. Increase the amount of compute that powers the LLM to process input faster

Ans: A

---

Q37:

After changing the response generating LLM in a RAG pipeline from GPT-4 to a model with a shorter context length that the company self-hosts, the Generative AI Engineer is getting the following error:
```json
{"error_code":"BAD_REQUEST", "message": "Bad request: rpc error: code = InvalidArgument desc = prompt token count (4595) cannot exceed 4096..."}
```
What TWO solutions should the Generative AI Engineer implement without changing the response generating model? (Choose two.)

A. Use a smaller embedding model to generate embeddings
B. Reduce the maximum output tokens of the new model
C. Decrease the chunk size of embedded documents
D. Reduce the number of records retrieved from the vector database
E. Retrain the response generating model using ALiBi

Ans: CD

---

Q38:

A Generative Al Engineer is building a system which will answer questions on latest stock news articles.
Which will NOT help with ensuring the outputs are relevant to financial news?

A. Implement a comprehensive guardrail framework that includes policies for content filters tailored to the finance sector.
B. Increase the compute to improve processing speed of questions to allow greater relevancy analysis
C. Implement a profanity filter to screen out offensive language.
D. Incorporate manual reviews to correct any problematic outputs prior to sending to the users

Ans: B

---

Q39:

A Generative Al Engineer is building a RAG application that answers questions about internal documents for the company SnoPen AI.
The source documents may contain a significant amount of irrelevant content, such as advertisements, sports news, or entertainment news, or content about other companies.
Which approach is advisable when building a RAG application to achieve this goal of filtering irrelevant information?

A. Keep all articles because the RAG application needs to understand non-company content to avoid answering questions about them.
B. Include in the system prompt that any information it sees will be about SnoPenAI, even if no data filtering is performed.
C. Include in the system prompt that the application is not supposed to answer any questions unrelated to SnoPen AI.
D. Consolidate all SnoPen AI related documents into a single chunk in the vector database.

Ans: C

---

Q40:

A Generative Al Engineer has successfully ingested unstructured documents and chunked them by document sections. They would like to store the chunks in a Vector Search index. The current format of the dataframe has two columns: (i) original document file name (ii) an array of text chunks for each document.
What is the most performant way to store this dataframe?

A. Split the data into train and test set, create a unique identifier for each document, then save to a Delta table
B. Flatten the dataframe to one chunk per row, create a unique identifier for each row, and save to a Delta table
C. First create a unique identifier for each document, then save to a Delta table
D. Store each chunk as an independent JSON file in Unity Catalog Volume. For each JSON file, the key is the document section name and the value is the array of text chunks for that section

Ans: B

---

Q41:

A Generative AI Engineer has created a RAG application which can help employees retrieve answers from an internal knowledge base, such as Confluence pages or Google Drive. The prototype application is now working with some positive feedback from internal company testers. Now the Generative Al Engineer wants to formally evaluate the system’s performance and understand where to focus their efforts to further improve the system.
How should the Generative AI Engineer evaluate the system?

A. Use cosine similarity score to comprehensively evaluate the quality of the final generated answers.
B. Curate a dataset that can test the retrieval and generation components of the system separately. Use MLflow’s built in evaluation metrics to perform the evaluation on the retrieval and generation components.
C. Benchmark multiple LLMs with the same data and pick the best LLM for the job.
D. Use an LLM-as-a-judge to evaluate the quality of the final answers generated.

Ans: B

---

Q42:

A Generative Al Engineer has already trained an LLM on Databricks and it is now ready to be deployed.
Which of the following steps correctly outlines the easiest process for deploying a model on Databricks?

A. Log the model as a pickle object, upload the object to Unity Catalog Volume, register it to Unity Catalog using MLflow, and start a serving endpoint
B. Log the model using MLflow during training, directly register the model to Unity Catalog using the MLflow API, and start a serving endpoint
C. Save the model along with its dependencies in a local directory, build the Docker image, and run the Docker container
D. Wrap the LLM’s prediction function into a Flask application and serve using Gunicorn

Ans: B

---

Q43:

A Generative AI Engineer developed an LLM application using the provisioned throughput Foundation Model API. Now that the application is ready to be deployed, they realize their volume of requests are not sufficiently high enough to create their own provisioned throughput endpoint. They want to choose a strategy that ensures the best cost-effectiveness for their application.
What strategy should the Generative AI Engineer use?

A. Switch to using External Models instead
B. Deploy the model using pay-per-token throughput as it comes with cost guarantees
C. Change to a model with a fewer number of parameters in order to reduce hardware constraint issues
D. Throttle the incoming batch of requests manually to avoid rate limiting issues

Ans: B

---

Q44:

A Generative AI Engineer is building an LLM to generate article summaries in the form of a type of poem, such as a haiku, given the article content. However, the initial output from the LLM does not match the desired tone or style.
Which approach will NOT improve the LLM’s response to achieve the desired response?

A. Provide the LLM with a prompt that explicitly instructs it to generate text in the desired tone and style
B. Use a neutralizer to normalize the tone and style of the underlying documents
C. Include few-shot examples in the prompt to the LLM
D. Fine-tune the LLM on a dataset of desired tone and style

Ans: B

---

Q45:

A Generative AI Engineer is creating an LLM-powered application that will need access to up-to-date news articles and stock prices.
The design requires the use of stock prices which are stored in Delta tables and finding the latest relevant news articles by searching the internet.
How should the Generative AI Engineer architect their LLM system?

A. Use an LLM to summarize the latest news articles and lookup stock tickers from the summaries to find stock prices.
B. Query the Delta table for volatile stock prices and use an LLM to generate a search query to investigate potential causes of the stock volatility.
C. Download and store news articles and stock price information in a vector store. Use a RAG architecture to retrieve and generate at runtime.
D. Create an agent with tools for SQL querying of Delta tables and web searching, provide retrieved values to an LLM for generation of response.

Ans: D

---

Q46:

A Generative AI Engineer is designing a chatbot for a gaming company that aims to engage users on its platform while its users play online video games.
Which metric would help them increase user engagement and retention for their platform?

A. Randomness
B. Diversity of responses
C. Lack of relevance
D. Repetition of responses

Ans: B

---

Q47:

A Generative AI Engineer received the following business requirements for an external chatbot.
The chatbot needs to know what types of questions the user asks and routes to appropriate models to answer the questions. For example, the user might ask about upcoming event details. Another user might ask about purchasing tickets for a particular event.
What is an ideal workflow for such a chatbot?

A. The chatbot should only look at previous event information
B. There should be two different chatbots handling different types of user queries.
C. The chatbot should be implemented as a multi-step LLM workflow. First, identify the type of question asked, then route the question to the appropriate model. If it’s an upcoming event question, send the query to a text-to-SQL model. If it’s about ticket purchasing, the customer should be redirected to a payment platform.
D. The chatbot should only process payments

Ans: C

---

Q48:

A Generative Al Engineer is tasked with developing an application that is based on an open source large language model (LLM). They need a foundation LLM with a large context window.
Which model fits this need?

A. DistilBERT
B. MPT-30B
C. Llama2-70B
D. DBRX

Ans: D

---

Q49:

A Generative AI Engineer wants one code-based scorer to report three separate metrics for each trace: tone, length and citation count. Each metric must appear as its own metric in the evaluation results. What should the scorer return?

A.A single Feedback whose rationale lists all three values
B.A dictionary that maps each metric name to its value
C.A list of Feedback objects, each with a distinct name
D.A list of three Feedback objects that have no names

Ans: C

---

Q50:

A Generative AI Engineer deployed a RAG agent to Model Serving with the Agent Framework. Several production answers are wrong, and the engineer needs to see which document chunks the agent retrieved for those specific requests. Which data source should the engineer inspect?

A.The MLflow traces logged for the agent's requests
B.The endpoint usage system table, filtered by requester
C.The billing usage system table, filtered by endpoint
D.The endpoint health metrics at the time of each request

Ans: A

---

Q51:

A Generative AI Engineer adds a new tool to a custom MCP server created from the Databricks Apps MCP server template, by defining a Python function with the @mcp.tool() decorator. What must the function include so that agents can decide when to call the tool?


A.A matching Unity Catalog function definition
B.A docstring that describes what the tool does
C.An entry in the app's OpenAPI specification
D.A function name that starts with the mcp- prefix

Ans: B

---

Q52:

A Generative AI Engineer is building a support assistant over product reports. Each chunk in the index carries product_line and fiscal_year metadata. Users ask questions such as 'What were the known issues for the X200 line in 2023?', but retrieval often returns chunks from other years and products. Which change to the RAG chain addresses this most directly?


A.Add few-shot examples to the generation prompt
B.Append the full chat history to every retrieval query
C.Extract product and year from the query as filters
D.Increase num_results so that the right chunks are included

Ans: C

---

Q53:

A Generative AI Engineer exposes a Foundation Model APIs pay-per-token endpoint to an internal chat app. The security team requires that requests and responses with violent or hateful content be blocked at the endpoint level, without changing application code. Which feature should the engineer configure?


A.AI Guardrails safety filtering
B.Traffic splitting across models
C.Usage tracking with system tables
D.Rate limits on queries per minute

Ans: A

---

Q54:

Another team built a chat agent and deployed it to a Model Serving endpoint with tracing enabled. A Generative AI Engineer does not have the agent's source code but must evaluate it on a curated dataset, letting MLflow call the agent for every record and collect its traces for the judges. How should the engineer run the evaluation?


A.Copy rows from the endpoint's inference table and score them as pre-computed outputs
B.Wrap the endpoint with mlflow.genai.to_predict_fn and pass it as the predict_fn
C.Ask the other team for the source code and rebuild the agent in the notebook first
D.Call mlflow.genai.evaluate with only the dataset and scorers so it finds the endpoint

Ans: B

---

Q55:

A Generative AI Engineer wants to assess a RAG chatbot's responses for hallucinations relative to the retrieved context and for harmful or toxic content. No ground-truth answers or expected facts are available. Which TWO built-in MLflow judges should be used?

Select all that apply.


A.RetrievalSufficiency
B.Correctness
C.ExpectationsGuidelines
D.RetrievalGroundedness
E.Safety

Ans: DE

---

Q56:

A Generative AI Engineer traces a customer support agent with MLflow. User messages often contain email addresses and card numbers. Security policy states that these values must never be sent to or stored in the tracing backend, not even temporarily. What should the engineer do?


A.Give analysts a dynamic view over the trace tables that hides the sensitive columns
B.Apply a Unity Catalog column mask to the trace table columns that hold span inputs and outputs
C.Register a span processor in the agent that redacts span inputs and outputs before export
D.Run a scheduled pipeline that masks the stored trace tables, then restrict access to the raw tables

Ans: C

---

Q57:

A Generative AI Engineer is chunking a long FAQ page with about 200 question-and-answer pairs of very different lengths. With fixed 500-character chunks, many chunks hold the end of one answer and the start of the next question, and answers get mixed up. Which chunking approach fits this document best?


A.Keep 500-character chunks and add 100 characters of overlap
B.Embed the whole FAQ page as a single chunk to avoid any split
C.Cut the chunk size to 200 characters so each chunk covers less text
D.Split at each question, so every chunk is one complete Q&A pair

Ans: D

---

Q58:

A team registered span processors that redact card numbers from the MLflow traces of its agent. Compliance now asks whether this also stops card numbers typed by users from reaching the LLM. What should the Generative AI Engineer answer?


A.Yes, because the processors rewrite each request before the agent sends it to the model
B.No, because span processors run on the tracing server after the trace is stored
C.Yes, but only for spans of type LLM, whose inputs are redacted before the model call
D.No, they only change what the trace records; the agent still handles the original text

Ans: D

---

Q59:

A Generative AI Engineer is building an interactive catalog for a company's inventory system that allows users to search for any item using a plain-text description. There are currently about 17,000 items, and new items are not frequently added. They need a solution that will be the most cost-effective and easy for the company to maintain.
Which solution should the engineer choose?
A. Standard vector search with Databricks-managed embeddings and a Delta Sync index, continuous sync.
B. Storage-optimized vector search with a Direct Vector Access index, triggered sync.
C. Standard vector search with self-managed embeddings and a Delta Sync index, continuous sync.
D. Standard vector search with Databricks-managed embeddings and a Delta Sync index, triggered sync.

Ans: D

---

Q60:

A Generative AI Engineer has deployed a RAG application to production. Its Vector Search index is built from a Delta table that receives incremental updates every hour from an upstream ETL pipeline. The team wants the index to automatically reflect source-table changes without manual re-indexing and without changing the endpoint used by downstream applications.
Which approach should the engineer use?
A. Use a Delta Sync index so changes in the source Delta table are automatically synchronized to the index.
B. Update the pipeline mode to continuous mode rather than triggered mode.
C. Replace the current index with a Direct Vector Access index and push updates through a custom streaming job.
D. Schedule a job to rebuild the index every hour after the ETL pipeline finishes.

Ans: A

---

Q61:

A Generative AI Engineer is experimenting with using parameters to configure an agent in Mosaic Agent Framework. However, they are struggling to get the agent to respond with relevant information with this configuration:
config = { " prompt_template " : " You are a trivia bot. Generate a question based on the user ' s input:
{user_input} " , " input_vars " : [ " user_input " ], " parameters " : { " temperature " : 0.01, " max_tokens " :
500}}
Which error is causing the problem?
A. The prompt does not list available agents for the LLM to call
B. The prompt does not parse the user ' s input vars
C. The prompt is not wrapped in ChatModel
D. The prompt does not set the retriever schema

Ans: B

---

Q62:

A Generative AI Engineer is developing an agent system using a popular agent-authoring library. The agent comprises multiple parallel and sequential chains. The engineer encounters challenges as the agent fails at one of the steps, making it difficult to debug the root cause. They need to find an appropriate approach to research this issue and discover the cause of failure. Which approach do they choose?
A. Deconstruct the agent into independent steps to simplify debugging.
B. Enable MLflow tracing to gain visibility into each agent ' s behavior and execution step.
C. Run MLflow.evaluate to determine root cause of failed step.
D. Implement structured logging within the agent ' s code to capture detailed execution information.

Ans: B

---

Q63:

A Generative AI Engineer is evaluating a customer-support agent in Databricks. The team needs to score each response on a domain-specific policy: the answer must cite an approved refund rule and must not mention unsupported escalation paths. Built-in evaluation metrics do not capture this logic. The team wants the metric to run during agent evaluation in Databricks and return a repeatable, structured score for each trace.
Which approach should the engineer use?
A. Log the traces to MLflow v3.x and review failures in the UI without defining a scorer.
B. Use only latency and token-count metrics because custom policy checks are not supported in evaluation workflows.
C. Create a custom MLflow scorer that inspects agent outputs against the policy and pass it into the evaluation run.
D. Add the policy text to the system prompt and rely on the model's self-reported compliance as the evaluation result.

Ans: C

---

Q64:

A Generative Al Engineer is ready to deploy an LLM application written using Foundation Model APIs. They want to follow security best practices for production scenarios Which authentication method should they choose?
A. Use an access token belonging to any workspace user
B. Use a frequently rotated access token belonging to either a workspace user or a service principal
C. Use OAuth machine-to-machine authentication
D. Use an access token belonging to service principals

Ans: C

---

Q65: 

A team wants to serve a code generation model as an assistant for their software developers. It should support multiple programming languages. Quality is the primary objective.
Which of the Databricks Foundation Model APIs, or models available in the Marketplace, would be the best fit?
A. BGE-large
B. Llama2-70b
C. CodeLlama-34B
D. MPT-7b

Ans: C

---

Q66:

Which of the following statements accurately identifies differences between the evaluation phase and the monitoring phase in the Generative AI application lifecycle within Databricks?

A. The evaluation phase ensures the agent's responses comply with business rules in production, whereas the monitoring phase is focused on SLA and performance metrics.
B. The evaluation phase uses all inference history to assess agent performance and readiness for production, while the monitoring phase uses only new inference-table records to monitor performance.
C. The evaluation phase logs and traces live API calls in production, while the monitoring phase runs metrics on inference tables containing those traces.
D. The evaluation phase uses Mosaic AI Agent Evaluation and an evaluation dataset to assess an agent's performance metrics and traces, while the monitoring phase relies on inference tables as source data for creating a metrics profile.

Ans: D

---

Q67:

A Generative AI Engineer creates a Delta Sync Index over a chunk table with about 40 columns and, to save resources, indexes only some of them. The agent filters every query by product_line and shows the doc_uri of each result as a citation. Besides the primary key and the text and embedding columns, which TWO columns must be included in the index?

A.doc_uri, because only indexed columns can be returned in results
B.Every remaining column, since the index must mirror its source table
C.The change data feed column, so that the index can keep syncing
D.A last_modified column, so that results can be ranked by recency
E.product_line, because only indexed columns can be used as filters

Ans: AE

---

Q68:

A Generative AI Engineer runs a nightly SQL job that calls ai_query with a Databricks-hosted chat model to pull the title, authors and keywords from paper abstracts. The output must arrive as a typed STRUCT so it can be written straight to a table. Which ai_query argument should be used?

A.returnType with the STRUCT definition of the expected columns
B.failOnError set to false so malformed rows return an error message
C.responseFormat with a DDL-style STRUCT definition of the fields
D.modelParameters with temperature set to 0 for deterministic output

Ans: C

Q69:

A Generative AI Engineer is deploying a public-facing assistant for a consumer brand. The legal team requires the engineer to detect any responses that contain harmful, offensive or toxic content in production traffic, where no reference answers exist. Which metric should the engineer monitor?


A.Correctness of each response against expected facts
B.Safety of each response returned to users
C.Relevance of the retrieved chunks to the request
D.Total token count of each request to the model

Ans: B

---

Q70:

A Generative AI Engineer authors a support agent with the MLflow ResponsesAgent interface. Each request must also carry a session ID and client type, and each response must return links to the retrieved sources for the UI, but none of these values should enter the chat history. How should these be defined?

A.Pass them in custom_inputs and return the source links in custom_outputs
B.Encode them in the system prompt and ask the model to repeat them verbatim
C.Append them as text to the user message and the final assistant message
D.Store them in a separate Delta table keyed by request and look them up later

Ans: A

---

Q71:

A customer-facing assistant queries a standard Vector Search endpoint whose index uses Databricks-managed embeddings. Its queries authenticate with a personal access token, use ANN with num_results of 10, and the embedding model endpoint has scale to zero enabled. Query latency must drop. Which TWO changes should the Generative AI Engineer make?

Select all that apply.

A.Authenticate with a service principal OAuth token instead of the PAT
B.Switch every query from ANN to hybrid search
C.Increase num_results so that fewer follow-up queries are needed
D.Move the index to a storage-optimized endpoint
E.Disable scale to zero on the embedding model serving endpoint

Ans: AE

---

Q72:

A Generative AI Engineer has traced a RAG agent with MLflow and wants to check, for each query, whether the retrieved chunks are relevant to the user's request. No labeled answers or expected facts exist yet. Which built-in MLflow judge should be used?


A.RetrievalRelevance
B.RetrievalSufficiency
C.Correctness
D.RelevanceToQuery

Ans: A

---

Q73:

A support assistant answers well about older products but fails on features released in the last two months. Evaluation shows the retrieved chunks match the question topic but never mention the new features, and the corpus only holds product manuals that are updated once a year. What should the Generative AI Engineer do first?


A.Add a reranker to reorder the manual chunks that are retrieved
B.Increase num_results so that more manual chunks reach the prompt
C.Fine-tune the LLM on the manuals so that it memorizes product details
D.Add sources such as release notes and ingest them incrementally

Ans: D

---

Q74:

A Generative AI Engineer has PDF files in a Unity Catalog volume and must make them searchable through a Delta Sync Vector Search index that uses Databricks-computed embeddings on a standard endpoint. Which sequence of operations is correct?


A.Parse and chunk the files, store each document's chunks as an array column in a single row, save as a Delta table, then create the index
B.Load files as binaryFile, parse, chunk and explode to one row per chunk with a unique ID, save as Delta, enable change data feed, create the index
C.Load files as binaryFile, create the index directly on the volume path, and let the index parse and chunk the documents during its first sync run
D.Compute embeddings in the notebook, create a Direct Vector Access index, then write the chunk table so the index syncs it automatically

Ans: B

---

Q75: 

A team has a working agent built with a third-party agent framework and does not want to rewrite it. The agent must still work with Databricks logging, tracing, evaluation, deployment and monitoring. What should the Generative AI Engineer do?


A.Rewrite the agent in LangChain, the only framework that is supported
B.Register every agent step as a Unity Catalog function and drop the framework
C.Expose the agent through a Vector Search index used as a retriever tool
D.Wrap the existing agent in the MLflow ResponsesAgent interface

Ans: D

---

Q76:

What is the most suitable library for building a multi-step LLM-based workflow?

A.Pandas
B.TensorFlow
C.PySpark
D.LangChain

Ans: D

---

Q77:

When developing an LLM application, it’s crucial to ensure that the data used for training the model complies with licensing requirements to avoid legal risks.
Which action is NOT appropriate to avoid legal risks?

A.Reach out to the data curators directly before you have started using the trained model to let them know.
B.Use any available data you personally created which is completely original and you can decide what license to use.
C.Only use data explicitly labeled with an open license and ensure the license terms are followed.
D.Reach out to the data curators directly after you have started using the trained model to let them know.

Ans: D

---

Q78:

What is an effective method to preprocess prompts using custom code before sending them to an LLM?

A.Directly modify the LLM’s internal architecture to include preprocessing steps
B.It is better not to introduce custom code to preprocess prompts as the LLM has not been trained with examples of the preprocessed prompts
C.Rather than preprocessing prompts, it’s more effective to postprocess the LLM outputs to align the outputs to desired outcomes
D.Write a MLflow PyFunc model that has a separate function to process the prompts

Ans: D
---

Q79:

Which indicator should be considered to evaluate the safety of the LLM outputs when qualitatively assessing LLM responses for a translation use case?

A.The ability to generate responses in code
B.The similarity to the previous language
C.The latency of the response and the length of text generated
D.The accuracy and relevance of the responses

Ans: D

---

Q80:

A company has a typical RAG-enabled, customer-facing chatbot on its website.
```
___________
|User      |        ______       ______
|Questions | -----> |1.  |  ---> | 2. |
|__________|        |____|       |____|
       |_______________________      |
                               |     |               
 __________                    |     |
|          |     _____        _v___  |
| Output   |<---| 4.  |<-----| 3. |  |
|__________|    |_____|      |____|<-|
```
Select the correct sequence of components a user’s questions will go through before the final output is returned. Use the diagram above for reference.


A. 1. embedding model, 2. vector search, 3. context-augmented prompt, 4. response-generating LLM
B. 1. context-augmented prompt, 2. vector search, 3. embedding model, 4. response-generating LLM
C. 1. response-generating LLM, 2. vector search, 3. context-augmented prompt, 4. embedding model
D. 1. response-generating LLM, 2. context-augmented prompt, 3. vector search, 4. embedding model

Ans: A

---

1-10 source doc: https://www.examtopics.com/exams/databricks/certified-generative-ai-engineer-associate/view/
11-12 source doc: https://www.certfun.com/databricks/databricks-generative-ai-engineer-associate-certification-sample-questions
13- 22 source doc : https://www.koreadumps.com/Databricks-Generative-AI-Engineer-Associate-practice-test.html
23- 36 source doc : https://www.itexams.com/exam/Certified-Generative-AI-Engineer-Associate
37 - 48 source doc: https://www.certlibrary.com/exam/Certified%20Generative%20AI%20Engineer%20Associate
49-58 source doc: https://www.certifydeck.com/en/certifications/databricks-generative-ai-engineer-associate/demo/ecfd4bb7-88cd-4e8d-a748-3621e4f40dcf
59-65 source doc: https://www.freecram.com/Databricks-certification/Databricks-Generative-AI-Engineer-Associate-exam-questions.html
67- 75 source doc: https://www.certifydeck.com/en/certifications/databricks-generative-ai-engineer-associate/demo/46b770c5-9603-4f39-a61b-48bd88e06c93?q=1
76- 79 source doc: https://www.itexams.com/exam/Certified-Generative-AI-Engineer-Associate/1
80 source doc: https://www.certlibrary.com/exam/Certified%20Generative%20AI%20Engineer%20Associate
