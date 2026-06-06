## Prompt Engineering to "Building a Production-Grade Agentic AI Financial Intelligence Suite"
LinkedIn Article: https://www.linkedin.com/pulse/title-from-pdfs-profits-building-production-grade-ai-yanamandala-vu9qe

<p>Vibe-coded in 6 hours - knowing infrastructure and with experiences in DLNN, Transformers, and LangChain was able to ask Google AI (regular search) questions to get a complete AI Agent. Here are the prompts - included suggestions by Agent which I used
<p>Name of Model behind "Google Search" - Gemini 2.0 and the newer Gemini 3 Pro

#### Summary:
<p>I’ve collaborated with an AI Architect (Google to push past the basics). Together, we’ve built a robust, secure, and scalable Agentic RAG Pipeline designed for complex financial records—from double-entry bookkeeping to multi-category invoice triage.
<p>This isn't just a script; AI Architect provided a containerized ecosystem featuring MFA-secured Flask entry points, Streamlit-driven AI visualizations, and a ChromaDB vector brain that handles incremental indexing for thousands of records. The next goal for the User is to verify the script, test thoroughly and host for consumption. More features/functionalities can be implemented. For e.x. number of queries, rating by Users (similar to RLHF: Reinforced Learning with Human Fedback) to further enhance the application.

<p>After each response by the Agent, prompted Agent by asking leading questions/request to guide the Agent to complete the application. 
During the building of the scalable application, AI Agent also suggest minor feature improvement, or new features that align with the application being vibe-coded

#### Prompt RoadMap Summary
1. started with "Build a no-frills application" - using Hugging Face models, Langchain create a invoice reader to host as a Streamlit app
2. after few minor prompts and alterations to prompted Agent to add a dashboard, and a side-bar to streamlit app
3. asked the Agent to include ChromaDB to store tokens/embeddings of proprietary documents
4. after reviewing the code, asked the Agent to load from a documents from a directory instead of individual feed, and also asked Agent to check for newer addition to directory to auto-load docs
5. asked the agent to implement preview, summary, export, etc. features
6. to test the application later, asked the Agent to create a script to generate fake invoices to test the application
7. asked the Agent to extend the "invoice" application to be generic - load any financial document
8. Since PII (Personally Identifiable Information) may be in a financial document, asked Agent to include MFA
9. Instead of Streamlit, asked the Agent to implement as a Flask application - to host on web
10. Towards the end, Agent suggested that for portability, best to save as a "Docker Container"

#### Here is the "Prompt Roadmap" of how we engineered this from the ground up:
```
Jay> "You are an expert in building AI agents using Hugging Face models, LangChain, reading invoices from a folder, and interfacing with Streamlit."
Agent> [Suggestion] Start with a multi-stage pipeline: extraction (LayoutLM), orchestration (LangChain), and interface (Streamlit).
Jay> [Comment] Application is plain-vanilla style - very simple in-memory RAG implementation, only loading docs from a directory and query on the loaded docs
```
```
Jay> "Provide sample code for the LangChain extraction.
Agent> [Provided code] #  simple, but complete as a self-contained script
Jay> [Comment] Did a quick scan of the Agent AI generated code.
```
```
Jay> "Provide sample code for Streamlit dashboard that follows the extraction code."
Agent> [Provided code] # related to Streamlit app integration -> dashboard on the side
```
```
Jay> "Combine the two sections to split documents into chunks and store in ChromaDB; a RAG implementation."
## Combined RAG Invoice Agent<br>
Agent> [Provided code]
# Utilized pipelines and chains to query, basically built a RAG implementation: embeddings and chunks to load into ChromaDB and
retrieve later to support User queries. Code also included previous code generation snippets and provides one file
Jay> [Comment] this helps to later split into individual files/modules to streamline application for easy readability, fixing or cleaning, portability, etc.
Agent> [Provided code]
# Why the below codeworks<br>
# Chroma DB integration: using the Chroma integration allows the agent to perform similarity searches over large volumes of invoice text without reading every file every time
# Recursive Splitting: The RecursiveCharacterTextSplitter ensures that specific line items and addresses are kept together as much as possible
# Local Pipelines: By using HF pipeline, the entire extraction and querying process runs locally on your machine, ensuring data privacy for sensitive invoices
# Source Attribution: The "return_source_documents=True" flag in the RetrievalQA chain lets the user see exactly which PDF file the answer came from
```
```
Agent> [Suggestion] Let's add a 'Print to PDF' summary report feature to make findings actionable.
Jay> "Yes please."
Agent> [Provided code]
# To add a Print-to-PDF feature, use the FPDF library to generate a clean summary report from the query results.
# This allows you to export the agent's findings into a professional format
# pip install fpdf2
```
```
Agent> [Suggestion] We should add a PDF previewer to open specific source files side-by-side with the chat.
Jay> "Ok, sure."
Agent> [Provided code]
# Pro Features Added
# Unique Attribution: The report automatically parses LangChain Document Metadata to list exactly which files contributed to the answer
# In-Memory Generation: By Using dest='S',the PDF is generated in your RAM and passed directly to the Stream Download Button, 
# thus avoiding cluttered temporary files on the server
# Professional Formatting: Uses fpdf2 to ensure the layout remains consistent even with multi-line natural language responses
```
```
# Integrate Code with PDF Export
#  Add this function and UI block to the existing Streamlit app.
# This logic captures the query results and the source document names into a downloadable PDF

Agent> [Provided code]
# Why this is the "Expert Way"
# Contextual Preview: When the user asks "How much was the internet bill"?, the agent identifies the correct file via ChromaDB and automatically updates the PDF Viewwer to show the specific document
# State Management: By Storing current_view_file in st.sesssion_state, the PDF remains visible even if the user interacts with other parts of the dashboard
# Surgical Retrieval: The retriever doesn't just find text, it returns the metadata containing the file path, which we use to trigger the viewer
```
```
Agent> [Suggestion] Let's add a batch processing status bar to handle large volumes of data without freezing the UI.
Jay> "Yes please."
Agent> [Provided code]
# To make the View functionality Seamless, use the steamlit-odf-viewer component
# this allows the agent to not only answer your question but also visually highlight the source document side-by-side

Agent> [Suggestion] How about a 'Clear All Data' kill-switch for privacy and data integrity?
Jay> "Ok, but how is this helpful?" (Followed by deep-dive on incremental indexing and ID-based deletion).
Agent> [Provided code]
# Batch processing status bar with Progress TRACKING
# To handle large batches of files, we'll use the st.progress bar and st.status container. This ensures the UI doesn't look frozen, while the model processes each PDF file
# Replace your "Re-index Folder" button logic with this enhanced block

Agent> [Provided code]
# Key Workflow Enhancements:
# Granular Updates: Instead of using the generic DirectoryLoader, we loop through files manually to provide per-file status updates in the st.status container
# Visual Feedback: The progress bar gives the user an immediate sense of how long the remaining HF inference/embedding taks will take
# Cleanup: using .empty() on the status text and progress bar keeps the sidebar clean once the heavy lifting is finished
```
```
Jay> provide a data deletion feature
Agent> [Provided code]
# Data Deletion - clearing ChromaDB - FRESH START LOGIC
# Adding a "Clear-All" feature is the difference between a PoC and a production-ready tool
# In real-world invoice workflow, this is critical for 3 reasons:
# 1. Privacy & Compliance: If you finish processing sensitive financial data (e.g. medical/payroll invoices), you will need a kill switch to ensure no PII remains in ChromaDB or the local folder
# 2. Data Integrity: if you update an invoice or fix a typo in a PDF, Vector DBs often create duplicate entries rather than overwriting. Clearing the DB ensures your agent't is not hallucinating based on 'STLE' or old versions of the same invoice
# 3 Debugging: If the agent starts giving weird answers, a fresh start is the fastest way to trouble-shoot whether the is issues is HF model or a corrupted index

Agent [Provided code]
#Updating-to-incorporate-deletion
## This ensures your Streamlit app remains performant and your agent remains accurate by only querying the data you currently care about.
## Would you like to deploy this locally using Docker to make it easily shareable with your team?
```
```
Jay> I have few questions regarding data deletion and query
Jay> 1. Can't I just delete the invoice and embeddings related to this ID? 
Jay> 2. if I have thousands of such invoices, then each time there is an update for an invoice, have to start with a fresh copy of chunks?
Jay> 3. what if the QUERY is related to a customer, will the current code create a summary with links to PDFs?"""
Jay> Thank you in advance for your responses
Agent> Yes -> you don't have to wipe out the whole database. Chroma DB allows you to delete specific documents using their id

Agent> [Provided code]
# Moving from a Basic RAG to Production Document Management
# Trick -> when you ingest a file you must assign a unique-ID (like the file name -or- invoice number) to very chunk

Agent> [Provided code]
# To delete all chunks belonging to one file use: 
st.session_state.vectorstore.delete(ids=["inv_001.pdf_chunk_1", "inv_001.pdf_chunk_2"])

Agent> [Provided code]
# Handling Thousands of Invoices (Incremental Update)
# You never want to re-process thousands of files for one update. We use Incremental Indexing
#
# Logic : Before processing a file, check if its "Last Modified" timestamp or Filename already exists in the Chroma DB metadata
# LangChain Tool : Use the Indexing API. It automatically tracks which files are already in the database and only adds/updates the ones that changed. This keeps you agent fast and CPU usage low
```
```
Jay> We need a summary of the user query and followed by detailed info with clickable links to original documents
Agent> [Provided code]
# Customer Querires and Summary PDF links
# If you ask "Summarize all invoices for Customer X" the current code will find chunks most simlar to "Customer X"
# The Result : It will provide a summary of those specific chunks
# The PDF Links : Because we store the "source" path in the "metadata", the RetrievalQA chain returns a list of source documents
# Enancement: modify code to group the results by customer name and generate a clickable table in Streamlit using st:link_button or a custom HTML list that opens the corresponding PDF in your previewer

Agent> [Provided code]
# Incremental Indexing (Avoid Re-Processing)
# We use "State Manager" approach before processing, the agent checks if the file exists in ChromaDB metadata. If the file is updated, we delete the old-chunks by sourceID and re-add them
# Customer Summary with "Smart Links"
# when a query relates to a customer, we want the agent to list the invoices and provide ways to view them. Below are two methods
# Method A : Stremlit Link Button (Cleanest UI)

Jay> how about deleting a specific invoice data based on an ID
Agent> [Provided code]
# Deleting Specific Invoice Data
# If an Invoice is deleted from your folder, you can surgically remove its embeddings w/o touching the rest of your DB using a 'where filer'"""
```
```
Jay> "Provide code for st.link_button and custom HTML links to PDFs." this request was made to ensure User can have a look at the document. this has to be customized based on the application needed to view the invoice/finance document (sub-process)
Agent> [Suggestion] We should add a customer summary table that groups spending per file.
Jay> "Sure, will be useful."
Agent> [Provided code]
# Implementation NOTE : because web browsers block file:// links for security, the Expert REcommendation is to the PDFViewer, instead of direct link
# Instead of a direct link, make a button that sets 'st.session_state.current_view_file = <path" to open it instantly inside a Dashboard"""

Agent> [Provided code]
# Method B: Custom HTML Advanced Styling
# using "st.markdown" with "unsafe_allow_html=True" lets you create a compact bulleted list of links

Agent> [Provided code]
# To implement a professional customer summary we utilize "Metadata Aggregation". Instead of just returning text, the agent will parse the LangChain <p>source documents to create a structured table of invoices, their costs, and clickable links to privew them
# The Strategy : "Extract then Aggregate" - when a User asks about a customer we do two things :
#   Vector Search : find chunks related to the customer in ChromaDB
#   KKM Processing : Ask the model to return specific "Total" and "Date" for each file it found
# Implement " Customer Summary Table
#   Add this logic to your query block. It uses Pandas for grouping and st.dataframe with a "Link Column" Configuration

Agent> [Provided code]
# WHY is above Helpful
# Consolidated View: Instead of scrolling through long chat bubbles, users see a Pandas DataFrame which is the industry standard for financial summaries.
# One-Click Preview: By tying the Preview button to st.session_state.current_view_file, you bypass browser security issues with file:// links and use your built-in PDF Viewer instead.
# Scalability: Using drop_duplicates ensures that even if a customer name appears 20 times in one PDF, it only shows up as one row in your summary table
```
```
Agent> [Provided code]
# Integrating Excel Support
# Integrating an Excel Export makes your agent a true professional tool, allowing you to move data from the AI's "brain" into a format your accounting team can actually use
# Use OpenPyXL engine via Pandas to create a formatted .xsls file

# pip install openpyxl
# Excel Export & Grouped Summary Logic
# This function takes the documents retrieved by the LangChain Retriever and converts them to into a downloadable spreadsheet

# Why the above adds value :
# Structured Data : Unlike a PDF, and Excel file allows your team to perform operations on the spreadsheet
# Clean Formattings : By using OpenPyXL engine, the code automatically adjusts column width so the data looks clean as soon as it is opened

Agent> [Suggestion] Let's add an 'Export to Excel' feature for the accounting team.
Jay> "Ok, this enhancement would be very helpful."
```
```
Jay> "Write a script to create sample invoices and an AI script to categorize them."
Agent> [Provided code]
# To get your agent running, we first need data. We will use FPDF to generate "Synthetic" invoices and then a HF Zero-Shot Classification pipeline to categorize them without needing any training
# Script generates a folder of PDFs with different vendors and items to test your RAG Agent

Agent> [Suggestion] Integrate AI auto-categorization into the sidebar to label invoices as they arrive.
Jay> "Yes please."
Agent> [Provided code]
# Script AI Invoice Categorizer
# This script uses Hugging Face Pipeline to read the text and decide if it's "IT Services", "Office Supplies", or "Travel"
# Updated Sidebar : Batch Processing + AI Labeling
# This version of processing loop includes the ZeroShotClassificationPipeline to label each file before it is added to the Vector Store

Agent> [Suggestion] Show spending patterns using interactive Bar and Pie charts.
Jay> "Sure, show in both bar and pie charts."
Agent> [Provided code]
# To visualize your spending patterns, we will use Plotly, which integrates perfectly with streamlit to provide interactive charts
# 1. The Strategy : Data Aggregation
# First we extract the metadata from our ChromaDB to count how many invoices fall into each category. Since we are already storing the "category" and "total_amount" in the metadata, we can build a dashboard in seconds
# IMplement Bar and PIE Charts - add to sidebar -or- a dedicated "Analytics TAB
```
```
Jay> "Create a site with MFA and update code to be generic for any financial data (Double-entry bookkeeping)."
Agent> [Provided code]
# To finalize your AI Agent, we will implement a secure authentication layer and generalize the data pipeline to handle diverse financial records like ledgers or journal entires
# Secure MFA
# For a production-ready site that support both local and cloud hosting, use stream-lit authenticator library. It manages hashed passwords and sessions states natively

Agent> [Provided code for] """
# Implementation logic
# Local Hosting : Run VIA "streamlit run app.py" on your n/w
# Cloud Hosting : Deploy to Streamlit Community Cloud and use Secrets Management to store user credentials"""
Agent> [Provided code]
# The streamlit-authenticator library can be integrated using Python code, involving steps like loading a configuration file containing hashed-passwords, initializing the authenticator and handling the login process"""
```
```
Jay> "Show me how to configure MFA config.yaml with user roles for different data folders."
Agent> [Suggestion] Let's build an 'Admin Role Management' panel to update permissions dynamically.
Jay> "Sure... I want to see code to implement in other non-PII scenarios."
Agent> [Provided code] 
# To implement role-based access for data, you can define "role" for each user in streamlit-authenticator config.yaml file
# allows you to programatically restrict access to specific folders - ./data/admin_only, ./data/standard_records - based on provileges
# Add a "roles" list to each USER entry

Jay> "is it possible to host streamlit code in FLASK? If yes, please list and describe the steps to take and provide code changes to current code in app.py to make this happen"
Agent> [Suggestion] Use Nginx to proxy both apps under a single domain (Reverse Proxy).
Jay> "Yes please."
Agent> [Suggestion] Package everything (Nginx, Flask, Streamlit) into a single docker-compose.yml launch.
Jay> "Sure. Thank you."
```
```
Agent> [Suggestion] Set up a 'Shared Docker Volume' so both Flask and Streamlit containers see the same files in real-time.
Jay> "Ok."
Agent> [Provided code]
# Technically, you cannot "host" Streamlit code inside Flask because both are independent web servers (Streamlit uses Tornado and Flask uses its own Werkzeug server). 
# However, you can integrate them by running them alongside each other and using an <iframe> to embed the Streamlit dashboard into a Flask-served webpage
# The docker-compose.yml File 
# This file links the three services together in a private network, exposing only the Nginx port to the outside world

Agent> [Provided code]
# Integration Steps
# Run Separate Servers: You must start the Flask backend (usually port 5000) and the Streamlit frontend (usually port 8501) as two separate processes.
# HTML Embedding: Create a Flask route that serves an HTML template containing an <iframe> pointing to the Streamlit URL.
# Cross-Origin Settings: If hosting in the cloud, ensure the Streamlit configuration allows embedding (set frameAncestors to your Flask domain).
```
#### Conclusion:
Building with AI is no longer about asking a single question; it’s about a strategic dialogue. By layering security (MFA), DevOps (Docker/Nginx), and specialized AI logic (HuggingFace/RAG), we transformed a simple idea into a tool capable of navigating the complexities of modern finance.




