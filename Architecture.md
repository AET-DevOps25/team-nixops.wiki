## Top-Level Architecture

<img alt="architecture" src="https://github.com/user-attachments/assets/7c51fa38-f6b4-4ab3-bc62-8f872ad6b959" />

## Scraper

- Fetches course data by combining different TUM APIs
- Establishes connection between study programs and courses
- Abstracts away most of the complexity of the TUM database system

### Data Model

The scraper exposes the scraped data in a very simplified form, abstracting away most of the underlying complexity:

<img alt="scraper-model" src="https://github.com/user-attachments/assets/a5714561-b141-4fd5-9d24-a53f347e19a6" />

### Data Ingestion

Getting the data requires combining data scraped continuously and on-demand from both [TUMOnline (Campus API)](https://campus.tum.de/tumonline/) and the [TUM Nat Webservices (Nat API)](https://api.srv.nat.tum.de/public)

<img alt="scraper-dataflow" src="https://github.com/user-attachments/assets/e7cfcf7e-bc95-490c-8909-5669d5981650" />

## Schedule-Manager

- Used by the [genai service](#genai) with tool-calls
- Supports creating and editing schedules
- Pulls course data from the [scraper service](#scraper)
- Creates schedules and associated appointments for the calendar in the [client](#client)

The schedules managed for each user are temporary and expire after a certain time of not being accessed:

<img alt="schedule-manager-dark" src="https://github.com/user-attachments/assets/f5dad3fe-2fe6-4712-951e-c9c92b1d24c0" />

### Data Model

The schedule-manager further simplifies the data, but uses an ephemeral store to only store schedules as long as needed:

<img alt="schedule-manager-model" src="https://github.com/user-attachments/assets/d4b69fb7-d328-41da-95b2-1e8db17049c0" />

For the calendar the data is flattened into a single list of Appointments:

<img alt="schedule-manager-model2" src="https://github.com/user-attachments/assets/5b4466db-fbc5-4b86-9957-fc720550c972" />

## Embedding-Bridge

- Pulls data from the [scraper](#scraper) and [genai](#genai) services
- Determines which courses need to be embedded
- Sends data to [genai](#genai) and triggers a new embedding job
- Monitors the running embedding

The embedding-bridge makes embedding easily scalable, by simply increasing the number of embedding-bridge instances:

<img alt="embedding-bridge_dark" src="https://github.com/user-attachments/assets/2bee3832-e254-4dd8-931b-ad661072dcf5" />

## GenAI

### Technology
The GenAI microservice makes use of Langgraph & Langchain to facilitate purpose-driven LLM interaction. Coupled with FastAPI, a blazingly fast web framework, and Redis as a conversation state backend we can ensure a high-performance during peak usage hours.

In cooperation with the scraper microservice, this microservice embeds and stores data in the Milvus VectorDB which is later used by a retrieval tool in the LLM graph. By applying this RAG approach, users are able to search for up-to-date information contained in the TUM course/module database.

### Graph Structure

The LLM agent follows a predefined graph structure to conduct reasoning on the users request and acts accordingly. The agent is able to make use of a catalog of tools to fulfill the user's demands:
- retrieve_modules
- add_module_to_schedule
- remove_module_from_schedule
- get_schedule

In case the results returned by retrieve_modules — the VectorDB query tool — are not relevant to the user's question, the LLM agent rephrases the query and tries again. The schedule management tools (add_module_to_schedule, remove_module_from_schedule, get_schedule) can then be used to add the courses to the schedule, if so desired.

![langgraph](https://github.com/user-attachments/assets/b297d61d-bea7-4f40-a35c-d8ead7c5f7a9)

### Embedding

Using Milvus as its VectorDB, the GenAI microservice separates all study programs into separate collections. After the user chooses their preferred study program and semester combination, the matching collection in Milvus is picked and used for similarity searches via text embeddings using the cosine similarity metric.