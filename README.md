# Gemini Semantic Extractor
### AI-Powered Semantic Information Extraction Engine

<p align="center">

  **Transform Unstructured Text into Structured, Meaningful, and Actionable Information**

  An intelligent NLP-powered information extraction platform that leverages Google Gemini AI to identify entities, extract facts, detect events, discover relationships, and understand temporal information from complex natural language text.

</p>

---

## 1. Project Overview

**Gemini Semantic Extractor** is an AI-powered Semantic Information Extraction Engine designed to transform unstructured natural language content into structured and machine-readable information.

In today's digital world, enormous amounts of information are generated through news articles, research papers, business documents, reports, emails, conversations, and other textual sources. Although these documents contain valuable information, extracting meaningful facts and identifying relationships manually can be time-consuming and inefficient.

Traditional keyword-based extraction techniques often fail to understand contextual meaning, semantic relationships, event structures, and temporal references.

Gemini Semantic Extractor addresses this challenge by integrating Google's Gemini Generative AI capabilities with a Python-based backend and an interactive React frontend.

Users can submit paragraphs, articles, reports, or other textual content. The system processes the submitted content and identifies five major categories of semantic information:

1. **Named Entities:** Identifies people, organizations, locations, dates, numbers, and other important entities.
2. **Facts:** Extracts meaningful subject-predicate-object statements.
3. **Events:** Identifies activities, occurrences, and important events described in the text.
4. **Relationships:** Discovers semantic connections between identified entities.
5. **Temporal Information:** Extracts dates, durations, time expressions, and chronological references.

The extracted information is returned in structured JSON format, validated by the backend, stored in an SQLite database, and presented through an interactive dashboard.

### Project Goal

The primary objective is to build a practical, intelligent, and extensible NLP application that bridges the gap between unstructured human language and structured information.

The project demonstrates the practical application of:

- Natural Language Processing (NLP)
- Generative Artificial Intelligence
- Large Language Models (LLMs)
- Prompt Engineering
- Semantic Information Extraction
- Named Entity Recognition
- Knowledge Representation
- Relationship Extraction
- Event Detection
- Temporal Information Extraction
- Full-Stack Application Development
- REST API Development
- Database Management

---

## 2. Problem Statement

Most real-world information is stored in unstructured formats such as paragraphs, articles, documents, reports, and conversational text.

Extracting useful information from these sources introduces several challenges.

### Key Problems

**1. Unstructured Information**

Important information is embedded within lengthy paragraphs and documents, making it difficult to identify and organize manually.

**2. Entity Identification**

Identifying people, organizations, locations, dates, and other important entities requires contextual understanding.

**3. Fact Extraction**

Understanding who performed an action, what happened, and which entities were involved requires semantic interpretation.

**4. Relationship Discovery**

Traditional text-processing systems may identify individual entities but fail to understand how those entities are connected.

**5. Event Understanding**

Extracting events requires identifying actions, participants, locations, descriptions, and associated time references.

**6. Temporal Interpretation**

Natural language frequently contains complex temporal expressions such as:

- In 2020
- After three years
- Before the project started
- Between 2015 and 2022
- During the following decade

These expressions must be identified and represented in a structured format.

### Proposed Solution

Gemini Semantic Extractor uses a Generative AI-powered extraction pipeline to analyze text contextually and transform it into structured semantic information.

Instead of relying exclusively on predefined keywords or traditional extraction rules, the application uses Gemini to understand the meaning and context of submitted text.

---

## 3. Core Features

### 3.1 Named Entity Extraction

Identifies important entities appearing in the submitted text.

Supported entity categories include:

| Entity Type | Description | Example |
|---|---|---|
| PERSON | Names of individuals | Elon Musk |
| ORGANIZATION | Companies and institutions | SpaceX |
| LOCATION | Geographic locations | California |
| DATE | Calendar dates and years | 2024 |
| TIME | Time-related expressions | 10:30 AM |
| NUMBER | Numeric information | 500 |
| MONEY | Financial values | $10 million |
| OTHER | Other meaningful entities | Project Alpha |

**Example Input:**

"Elon Musk founded SpaceX in 2002. The company is headquartered in California."

**Example Extraction:**

- Elon Musk → PERSON
- SpaceX → ORGANIZATION
- 2002 → DATE
- California → LOCATION

Each entity can include its original text, category, position information, and confidence value when returned by the extraction model.

### 3.2 Semantic Fact Extraction

Extracts meaningful factual statements from natural language.

Facts are represented using the Subject-Predicate-Object (SPO) structure.

**Example:**

Input:

"Elon Musk founded SpaceX in 2002."

Extracted Fact:

| Subject | Predicate | Object |
|---|---|---|
| Elon Musk | founded | SpaceX |

This representation makes extracted information easier to search, organize, analyze, and process programmatically.

### 3.3 Event Extraction

Identifies important events and activities described in textual content.

An extracted event can contain:

- Event name
- Agent or participant
- Time reference
- Location
- Event description

**Example Input:**

"Microsoft acquired LinkedIn in 2016."

**Example Event:**

```json
{
  "name": "Acquisition",
  "agent": "Microsoft",
  "time": "2016",
  "location": null,
  "description": "Microsoft acquired LinkedIn in 2016."
}
```

### 3.4 Relationship Extraction

Identifies semantic relationships between entities.

The system represents connections between entities using structured relationship objects.

**Example:**

Input:

"Elon Musk founded SpaceX, and SpaceX operates in the aerospace industry."

Extracted Relationships:

```json
[
  {
    "source": "Elon Musk",
    "target": "SpaceX",
    "relation": "founder_of",
    "confidence": 0.98
  },
  {
    "source": "SpaceX",
    "target": "aerospace industry",
    "relation": "operates_in",
    "confidence": 0.95
  }
]
```

These relationships can be displayed through an interactive relationship graph.

### 3.5 Temporal Information Extraction

Identifies time-related expressions and chronological information.

The system extracts:

- Explicit dates
- Years
- Time expressions
- Durations
- Date ranges
- Relative temporal references
- Chronological sequences

**Example Input:**

"The company was established in 2010 and expanded internationally after five years."

**Example Extraction:**

```json
[
  {
    "expression": "2010",
    "normalized": "2010",
    "type": "DATE"
  },
  {
    "expression": "after five years",
    "normalized": "2015",
    "type": "RELATIVE_TIME"
  }
]
```

Note: Relative temporal normalization depends on the availability of a reliable reference date and sufficient contextual information.

### 3.6 Structured JSON Output

All extracted information is organized into a consistent JSON response.

The main extraction categories are:

- entities
- facts
- events
- relationships
- temporal

Structured output allows the extracted information to be reused in other applications, databases, analytics pipelines, and knowledge representation systems.

### 3.7 Interactive Dashboard

The React frontend provides an intuitive interface for submitting text and examining extraction results.

Dashboard capabilities include:

- Text input panel
- Extraction button
- Character counter
- Sample text selection
- Loading indicators
- Result tabs
- Entity cards
- Fact visualization
- Event cards
- Relationship visualization
- Temporal timeline
- Extraction history
- Toast notifications

### 3.8 Extraction History

Previously processed documents are stored in SQLite.

Users can access previously generated extraction records through the history interface.

History functionality includes:

- View previously processed documents
- Retrieve extraction results
- Open individual extraction records
- Delete stored documents
- Review previous extraction activity

### 3.9 Relationship Graph Visualization

The application can visualize semantic connections between extracted entities.

Graph components represent:

- Entities as nodes
- Semantic relationships as edges
- Relationship labels
- Connected entity structures

React Flow can be used to implement interactive graph visualization.

### 3.10 Temporal Timeline Visualization

Temporal information can be presented through a chronological timeline.

This makes it easier to understand the order of events, associated dates, and time-based references extracted from textual content.

---

## 4. Technology Stack

The project uses a lightweight full-stack architecture.

### Frontend Technologies

| Technology | Purpose |
|---|---|
| React.js | User interface development |
| Vite | Frontend development and build tooling |
| JavaScript | Application logic |
| Tailwind CSS | Responsive styling |
| Axios | Backend API communication |
| React Router | Application navigation |
| Framer Motion | UI animations |
| Lucide React | Interface icons |
| React Flow | Relationship graph visualization |
| React Hot Toast | Notifications |

### Backend Technologies

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | REST API development |
| Uvicorn | ASGI application server |
| Pydantic | Request and response validation |
| SQLAlchemy | Database ORM |
| Google Gemini API | AI-powered semantic extraction |
| Python-dotenv | Environment configuration |
| Pytest | Backend testing |

### Database

**SQLite**

SQLite is used to persist documents and their associated extraction information.

It is suitable for this practice-level application because it:

- Requires no separate database server.
- Stores information in a local database file.
- Integrates easily with SQLAlchemy.
- Supports structured relational data.
- Simplifies local development and testing.

### AI Technology

**Google Gemini API**

The application uses Google's Gemini model for contextual semantic extraction.

The model processes natural language content and generates structured extraction results according to the application's prompt and output schema.

The model is accessed through a cloud API. Therefore, local GPU acceleration is not required for the AI inference component.

---

## 5. System Architecture

Gemini Semantic Extractor follows a simple three-layer architecture.

```text
                  USER
                    |
                    v
       +--------------------------+
       |       REACT FRONTEND     |
       |                          |
       |  Text Input Interface    |
       |  Extraction Dashboard    |
       |  Result Visualization    |
       |  History Interface       |
       +------------+-------------+
                    |
                    | HTTP / JSON
                    |
                    v
       +--------------------------+
       |       FASTAPI BACKEND    |
       |                          |
       |  API Routers             |
       |  Request Validation      |
       |  Extraction Service      |
       |  Response Parser         |
       |  Error Handling          |
       +------------+-------------+
                    |
             +------+------+
             |             |
             v             v
     +-------------+  +-------------+
     | GEMINI API  |  |   SQLITE    |
     |             |  |             |
     | Semantic    |  | Documents   |
     | Extraction  |  | Entities    |
     | JSON Output |  | Facts       |
     |             |  | Events      |
     +-------------+  | Relations   |
                      | Temporal    |
                      +-------------+
```

### Architecture Workflow

**Step 1: User Input**

The user enters an article, paragraph, report, or other textual content through the React interface.

**Step 2: API Request**

The frontend sends the submitted text to the FastAPI backend using an HTTP POST request.

**Step 3: Input Validation**

The backend validates the submitted content using Pydantic schemas.

**Step 4: Prompt Construction**

The extraction service prepares a structured prompt describing the extraction requirements and expected JSON format.

**Step 5: Gemini Processing**

The backend sends the prompt and input text to the Google Gemini API.

**Step 6: Response Parsing**

The Gemini response is parsed and validated to ensure it follows the expected extraction structure.

**Step 7: Database Persistence**

The document and extracted semantic information are stored using SQLAlchemy and SQLite.

**Step 8: API Response**

The backend returns structured extraction results to the frontend.

**Step 9: Result Visualization**

The React dashboard displays entities, facts, events, relationships, and temporal information in separate sections.

---

## 6. Project Workflow

The complete extraction pipeline follows this process:

```text
        Unstructured Text
                |
                v
        Input Validation
                |
                v
        Prompt Construction
                |
                v
         Gemini API Call
                |
                v
       Semantic Understanding
                |
                v
       Structured JSON Output
                |
                v
        Response Validation
                |
                v
        Database Persistence
                |
                v
        Frontend Visualization
                |
        +-------+-------+
        |       |       |
        v       v       v
     Entities Facts  Events
        |       |       |
        +-------+-------+
                |
                v
     Relationships + Temporal
                |
                v
       Interactive Dashboard
```

---

## 7. Database Design

The application uses SQLAlchemy models to organize extracted information.

### 7.1 Document

Stores the original textual content and extraction metadata.

Suggested fields:

- id
- original_text
- created_at
- updated_at
- extraction_status

### 7.2 Entity

Stores entities extracted from documents.

Suggested fields:

- id
- document_id
- text
- type
- start_position
- end_position
- confidence

### 7.3 Fact

Stores subject-predicate-object facts.

Suggested fields:

- id
- document_id
- subject
- predicate
- object

### 7.4 Event

Stores identified events and their contextual information.

Suggested fields:

- id
- document_id
- name
- agent
- time
- location
- description

### 7.5 Relationship

Stores semantic connections between entities.

Suggested fields:

- id
- document_id
- source
- target
- relation
- confidence

### 7.6 Temporal Information

Stores temporal expressions identified in the original content.

Suggested fields:

- id
- document_id
- expression
- normalized
- type

Foreign-key relationships connect the extracted records to their parent document.

The actual database schema should follow the implemented SQLAlchemy models.

---

## 8. Backend Architecture

The backend is developed using FastAPI and follows a modular structure.

### Main Backend Components

**main.py**

Initializes the FastAPI application and registers API routers and middleware.

**config.py**

Loads environment variables and application configuration.

**database.py**

Creates the SQLAlchemy database engine, session factory, and declarative base.

**models/**

Contains database models for documents, entities, facts, events, relationships, and temporal information.

**schemas/**

Contains Pydantic models for request validation and API response serialization.

**routers/**

Defines the API endpoints for extraction, document management, entity access, and health checks.

**services/**

Contains business logic and external AI integration.

Important services include:

- gemini_service.py
- extraction_service.py
- prompt_builder.py
- response_parser.py

**utils/**

Provides reusable utilities for logging, validation, and exception handling.

**core/**

Contains application-level configurations such as CORS.

---

## 9. Frontend Architecture

The frontend is developed using React and Vite.

It separates application pages, reusable UI components, API communication, hooks, and utility functions.

### Main Frontend Modules

**Pages**

- HomePage
- ExtractPage
- ResultPage
- HistoryPage
- NotFoundPage

**Layout Components**

- Sidebar
- Navbar
- Layout

**Common Components**

- Button
- Card
- Badge
- Spinner
- Skeleton
- Toast
- EmptyState
- Modal

**Extraction Result Components**

- EntitiesPanel
- FactsPanel
- EventsPanel
- RelationshipsPanel
- TemporalPanel

**Visualization Components**

- RelationshipGraph
- GraphNode
- TemporalTimeline

**API Layer**

The API layer manages communication between the React frontend and FastAPI backend.

**Custom Hooks**

Custom React hooks manage extraction requests, document retrieval, and notifications.

---

## 10. Project Folder Structure

```text
gemini-semantic-extractor/
│
├── README.md
├── .gitignore
├── .env.example
│
├── backend/
│   ├── requirements.txt
│   ├── run.py
│   ├── alembic.ini
│   │
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── database.py
│   │   │
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   ├── document.py
│   │   │   ├── entity.py
│   │   │   ├── fact.py
│   │   │   ├── event.py
│   │   │   ├── relationship.py
│   │   │   └── temporal.py
│   │   │
│   │   ├── schemas/
│   │   │   ├── __init__.py
│   │   │   ├── document.py
│   │   │   ├── entity.py
│   │   │   ├── fact.py
│   │   │   ├── event.py
│   │   │   ├── relationship.py
│   │   │   ├── temporal.py
│   │   │   └── extraction.py
│   │   │
│   │   ├── routers/
│   │   │   ├── __init__.py
│   │   │   ├── extraction.py
│   │   │   ├── documents.py
│   │   │   ├── entities.py
│   │   │   └── health.py
│   │   │
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── gemini_service.py
│   │   │   ├── extraction_service.py
│   │   │   ├── prompt_builder.py
│   │   │   └── response_parser.py
│   │   │
│   │   ├── utils/
│   │   │   ├── __init__.py
│   │   │   ├── logger.py
│   │   │   ├── validators.py
│   │   │   └── exceptions.py
│   │   │
│   │   └── core/
│   │       ├── __init__.py
│   │       └── cors.py
│   │
│   ├── migrations/
│   │   ├── env.py
│   │   ├── script.py.mako
│   │   └── versions/
│   │       └── .gitkeep
│   │
│   ├── data/
│   │   └── semantic_engine.db
│   │
│   ├── tests/
│   │   ├── __init__.py
│   │   ├── conftest.py
│   │   ├── test_extraction.py
│   │   ├── test_documents.py
│   │   └── test_services.py
│   │
│   └── logs/
│       └── .gitkeep
│
├── frontend/
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── index.html
│   ├── .env.example
│   │
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       │
│       ├── api/
│       │   ├── axiosClient.js
│       │   ├── extractionApi.js
│       │   └── documentsApi.js
│       │
│       ├── components/
│       │   ├── layout/
│       │   ├── common/
│       │   ├── input/
│       │   ├── results/
│       │   ├── graph/
│       │   └── history/
│       │
│       ├── pages/
│       │   ├── HomePage.jsx
│       │   ├── ExtractPage.jsx
│       │   ├── ResultPage.jsx
│       │   ├── HistoryPage.jsx
│       │   └── NotFoundPage.jsx
│       │
│       ├── hooks/
│       │   ├── useExtraction.js
│       │   ├── useDocuments.js
│       │   └── useToast.js
│       │
│       ├── context/
│       │   └── ToastContext.jsx
│       │
│       ├── utils/
│       │   ├── formatters.js
│       │   ├── constants.js
│       │   └── sampleTexts.js
│       │
│       └── assets/
│           ├── logo.svg
│           └── illustrations/
│
└── docs/
    ├── screenshots/
    ├── API.md
    └── DEMO_SCRIPT.md
```

---

## 11. Installation and Setup

Follow these instructions to run the application locally.

### Prerequisites

Install the following software:

| Software | Recommended Version |
|---|---|
| Python | 3.10 or higher |
| Node.js | 18 or higher |
| npm | Compatible with Node.js |
| Git | Latest stable version |
| VS Code | Latest stable version |

You also need a Google Gemini API key.

### Step 1: Clone the Repository

```bash
git clone https://github.com/vishakha2121/gemini-semantic-extractor.git

cd gemini-semantic-extractor
```

### Step 2: Configure the Backend

Navigate to the backend directory:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Step 3: Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
GEMINI_API_KEY=your_gemini_api_key_here

DATABASE_URL=sqlite:///./data/semantic_engine.db

APP_ENV=development
```

Replace the placeholder with your actual Gemini API key.

Obtain your API key from:

https://aistudio.google.com/app/apikey

**Important:** Never upload your actual `.env` file or API key to GitHub.

### Step 4: Start the Backend

From the backend directory:

```bash
uvicorn app.main:app --reload
```

The backend should be available at:

```text
http://127.0.0.1:8000
```

FastAPI Swagger documentation:

```text
http://127.0.0.1:8000/docs
```

Alternative API documentation:

```text
http://127.0.0.1:8000/redoc
```

### Step 5: Configure the Frontend

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install the frontend dependencies:

```bash
npm install
```

Create the frontend environment configuration if required by your implementation:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000
```

### Step 6: Start the Frontend

```bash
npm run dev
```

Vite will display the local development URL, typically:

```text
http://localhost:5173
```

Open this address in your browser.

### Step 7: Start Using the Application

1. Open the frontend application.
2. Navigate to the extraction interface.
3. Enter a paragraph or article.
4. Click the Extract button.
5. Wait for Gemini to process the content.
6. Review the extracted entities, facts, events, relationships, and temporal information.
7. Open the relationship graph and timeline.
8. Visit the history section to review saved extractions.

---

## 12. API Documentation

The backend exposes REST API endpoints for semantic extraction and document management.

### 12.1 Health Check

**Endpoint:**

```http
GET /api/health
```

**Purpose:**

Checks whether the backend service is operational.

### 12.2 Extract Semantic Information

**Endpoint:**

```http
POST /api/extract
```

**Purpose:**

Processes submitted text and extracts semantic information using Gemini.

**Example Request:**

```json
{
  "text": "Elon Musk founded SpaceX in 2002. The company is headquartered in California."
}
```

**Illustrative Response:**

```json
{
  "document_id": 1,
  "entities": [
    {
      "text": "Elon Musk",
      "type": "PERSON",
      "confidence": 0.98
    },
    {
      "text": "SpaceX",
      "type": "ORGANIZATION",
      "confidence": 0.99
    },
    {
      "text": "2002",
      "type": "DATE",
      "confidence": 0.97
    },
    {
      "text": "California",
      "type": "LOCATION",
      "confidence": 0.96
    }
  ],
  "facts": [
    {
      "subject": "Elon Musk",
      "predicate": "founded",
      "object": "SpaceX"
    }
  ],
  "events": [
    {
      "name": "Company Founding",
      "agent": "Elon Musk",
      "time": "2002",
      "location": null,
      "description": "Elon Musk founded SpaceX in 2002."
    }
  ],
  "relationships": [
    {
      "source": "Elon Musk",
      "target": "SpaceX",
      "relation": "founder_of",
      "confidence": 0.98
    }
  ],
  "temporal": [
    {
      "expression": "2002",
      "normalized": "2002",
      "type": "DATE"
    }
  ]
}
```

*Note: This is an illustrative response showing the intended response structure. Actual results depend on the model output and implemented validation schema.*

### 12.3 Get All Documents

**Endpoint:**

```http
GET /api/documents
```

**Purpose:**

Retrieves previously saved documents.

### 12.4 Get Document by ID

**Endpoint:**

```http
GET /api/documents/{document_id}
```

**Purpose:**

Retrieves an individual document and its extraction results.

### 12.5 Delete Document

**Endpoint:**

```http
DELETE /api/documents/{document_id}
```

**Purpose:**

Deletes a document and its associated extraction records according to the configured database relationship rules.

### 12.6 Retrieve Entities

**Endpoint:**

```http
GET /api/entities
```

**Purpose:**

Retrieves extracted entity information if this endpoint is implemented in the backend.

For the exact implemented API contract, refer to the FastAPI Swagger documentation.

---

## 13. Gemini AI Integration

Google Gemini is responsible for the semantic understanding and information extraction process.

### Extraction Process

1. Receive the original textual content.
2. Construct a prompt containing the extraction requirements.
3. Specify the required JSON structure.
4. Send the prompt to the Gemini API.
5. Receive the generated response.
6. Parse and validate the JSON.
7. Handle invalid or incomplete responses.
8. Store the validated information in the database.

### Prompt Engineering Strategy

The system uses structured prompt instructions to guide the model.

The prompt defines:

- The role of the model.
- The input text.
- The extraction categories.
- The expected JSON schema.
- Instructions to avoid unsupported information.
- Instructions to return only structured output.

Example system instruction:

"You are a semantic information extraction engine. Analyze the supplied text and extract entities, facts, events, relationships, and temporal information. Return the result in the requested JSON structure without adding explanations or Markdown."

### Why Gemini?

- Cloud-based inference.
- No local GPU requirement.
- Contextual language understanding.
- Structured response generation.
- Suitable for experimentation and practice-level applications.
- Easy integration with Python applications.

**Model Configuration:** The original project plan specifies Gemini 1.5 Flash. The availability of this model should be verified in Google AI Studio before configuring the application. The configured model name must match a currently available API model.

---

## 14. User Interface Design

The application is designed around a modern dark-themed dashboard.

### Design Principles

- Clean and minimal interface.
- Clear information hierarchy.
- Responsive layout.
- Consistent spacing.
- Reusable UI components.
- Accessible visual contrast.
- Interactive result visualization.

### Theme

The planned interface uses a dark visual theme with violet and indigo accents.

Suggested colors:

| UI Element | Color |
|---|---|
| Main Background | Slate 900 |
| Secondary Background | Slate 800 |
| Primary Accent | Violet 500 |
| Secondary Accent | Indigo 500 |
| Success | Emerald |
| Warning | Amber |
| Error | Rose |

### Main Dashboard Sections

**Home Dashboard**

Provides an overview of the application and access to extraction features.

**Text Extraction Interface**

Allows users to submit textual content and initiate semantic extraction.

**Extraction Results**

Displays extracted information through dedicated tabs.

**Relationship Visualization**

Displays entity relationships through a graph interface.

**Temporal Timeline**

Presents extracted temporal information chronologically.

**Extraction History**

Displays previously processed documents.

---

## 15. Error Handling and Validation

The backend should handle common application errors gracefully.

| Error Scenario | Expected Handling |
|---|---|
| Empty input | Return validation error |
| Missing API key | Report configuration error |
| Invalid API credentials | Report authentication failure |
| Gemini API unavailable | Return service error |
| Invalid JSON response | Handle parsing failure |
| Database failure | Log and report persistence error |
| Document not found | Return HTTP 404 |
| Invalid request structure | Return HTTP 422 |

### Validation Strategy

- Validate incoming text.
- Reject empty or invalid requests.
- Validate expected JSON fields.
- Handle optional extraction fields.
- Check database operations.
- Log unexpected exceptions.
- Return meaningful API error messages.

The frontend should also display user-friendly error notifications instead of exposing raw server exceptions.

---

## 16. Testing Strategy

Testing is important for maintaining application reliability.

The backend can use Pytest to validate API behavior and extraction services.

### Recommended Test Cases

**Extraction Tests**

- Extract information from a simple paragraph.
- Extract multiple entities from an article.
- Extract facts from multiple sentences.
- Identify events.
- Identify relationships.
- Extract temporal expressions.

**Validation Tests**

- Submit empty input.
- Submit invalid request data.
- Validate malformed JSON handling.
- Verify missing fields.

**Document Tests**

- Create a document.
- Retrieve all documents.
- Retrieve an individual document.
- Delete a document.
- Verify database persistence.

**Service Tests**

- Test Gemini service configuration.
- Mock external API responses.
- Test response parsing.
- Test API failure handling.

### Running Tests

From the backend directory:

```bash
pytest
```

For detailed test output:

```bash
pytest -v
```

Tests that depend on Gemini should use mocked API responses where appropriate so that automated tests do not require live API access.

---

## 17. Sample Input Scenarios

The following examples can be used to demonstrate the application.

### Scenario 1: Business Information

**Input:**

"Apple was founded by Steve Jobs, Steve Wozniak, and Ronald Wayne in 1976. The company is headquartered in Cupertino, California."

Expected extraction categories:

- Entities: Apple, Steve Jobs, Steve Wozniak, Ronald Wayne, 1976, Cupertino, California.
- Facts: Founders and headquarters information.
- Events: Company founding.
- Relationships: Founders associated with Apple.
- Temporal: 1976.

### Scenario 2: Technology Acquisition

**Input:**

"Microsoft acquired LinkedIn in 2016 for approximately $26.2 billion. The acquisition expanded Microsoft's professional networking capabilities."

Expected extraction categories:

- Entities: Microsoft, LinkedIn, 2016, $26.2 billion.
- Facts: Microsoft acquired LinkedIn.
- Events: Acquisition.
- Relationships: Microsoft acquired LinkedIn.
- Temporal: 2016.

### Scenario 3: Research and Development

**Input:**

"A research organization started an artificial intelligence project in January 2022. After two years of development, the team introduced a new machine learning platform in January 2024."

Expected extraction categories:

- Entities: Research organization, artificial intelligence project, machine learning platform.
- Facts: Project initiation and platform introduction.
- Events: Project initiation and product introduction.
- Relationships: Organization, team, project, and platform associations.
- Temporal: January 2022, after two years, January 2024.

---

## 18. Performance and Practical Considerations

The application is designed to run on a standard development laptop without requiring dedicated GPU hardware.

### CPU-Friendly Design

The semantic extraction process is performed through the Gemini cloud API.

Local machine responsibilities include:

- Running the React frontend.
- Running the FastAPI backend.
- Validating requests.
- Processing API responses.
- Persisting database records.
- Rendering extraction results.

No local LLM inference or model fine-tuning is required.

### Performance Factors

Actual application performance depends on:

- Input text length.
- Gemini API response time.
- Network connectivity.
- API rate limits.
- Response complexity.
- Database operations.
- Frontend rendering requirements.

### Practical Limitations

- Extraction accuracy depends on the input context and model response.
- Ambiguous statements may produce uncertain relationships.
- Temporal normalization may require additional contextual information.
- Gemini API usage is subject to account quotas and applicable pricing.
- API output should be validated before storage or downstream use.
- Extracted information should not automatically be treated as verified facts.

---

## 19. Security Considerations

Security is an important aspect of applications that integrate external AI services.

Recommended practices:

1. Store Gemini API credentials in environment variables.
2. Never commit API keys to GitHub.
3. Keep `.env` files inside `.gitignore`.
4. Validate all incoming API requests.
5. Handle external API errors safely.
6. Avoid exposing internal stack traces.
7. Apply reasonable input-size limits.
8. Avoid logging sensitive user-submitted content unnecessarily.
9. Restrict CORS to trusted frontend origins.
10. Do not expose API credentials in frontend code.

The Gemini API key must only be accessed from the backend.

---

## 20. Environment Configuration

### Backend `.env.example`

```env
GEMINI_API_KEY=your_api_key_here
DATABASE_URL=sqlite:///./data/semantic_engine.db
APP_ENV=development
```

### Frontend `.env.example`

```env
VITE_API_BASE_URL=http://127.0.0.1:8000
```

These files document the required environment variables without exposing actual credentials.

---

## 21. Future Enhancements

The project can be extended with additional NLP and knowledge-processing capabilities.

### 1. Multilingual Semantic Extraction

Support extraction from multiple languages, including English, Hindi, Marathi, Japanese, and other languages.

### 2. Document Upload

Allow users to upload PDF, DOCX, and TXT documents for automatic information extraction.

### 3. Knowledge Graph Integration

Integrate a graph database such as Neo4j to store and query complex relationships between entities.

### 4. Advanced Temporal Reasoning

Improve the interpretation of relative dates, event sequences, and temporal dependencies.

### 5. Entity Linking

Connect extracted entities to external knowledge bases such as Wikidata.

### 6. Confidence-Based Filtering

Allow users to filter extracted information according to confidence scores.

### 7. Advanced Search

Provide semantic search across previously processed documents.

### 8. Batch Extraction

Process multiple documents through a batch extraction pipeline.

### 9. Export Functionality

Allow users to export results into:

- JSON
- CSV
- Excel
- PDF

### 10. Extraction Analytics

Introduce dashboard analytics showing:

- Total processed documents.
- Total extracted entities.
- Entity category distribution.
- Most frequently detected relationships.
- Event distribution.
- Extraction activity over time.

### 11. Human-in-the-Loop Verification

Allow users to review, edit, approve, or reject extracted information before finalizing records.

### 12. Advanced Knowledge Representation

Extend the system to generate structured knowledge graphs and support more complex semantic reasoning workflows.

---

## 22. Learning Outcomes

This project provides practical experience in several important technical areas.

### Artificial Intelligence and NLP

- Understanding semantic information extraction.
- Working with large language models.
- Applying prompt engineering.
- Extracting named entities.
- Identifying facts and relationships.
- Processing temporal information.
- Generating structured JSON responses.

### Backend Development

- Building REST APIs using FastAPI.
- Designing modular Python applications.
- Validating requests using Pydantic.
- Integrating external AI APIs.
- Implementing exception handling.
- Managing database transactions.

### Frontend Development

- Building reusable React components.
- Developing interactive dashboards.
- Integrating REST APIs.
- Managing application state.
- Creating responsive interfaces.
- Visualizing structured information.

### Database Management

- Designing relational database models.
- Implementing foreign-key relationships.
- Working with SQLAlchemy.
- Persisting extracted information.
- Performing CRUD operations.

### Software Engineering

- Organizing full-stack applications.
- Separating business logic from API routes.
- Managing environment variables.
- Writing automated tests.
- Using Git and GitHub.
- Documenting software projects.

---

## 23. GitHub Repository

**Repository Name:** `gemini-semantic-extractor`

**GitHub URL:**

https://github.com/vishakha2121/gemini-semantic-extractor

### Clone Repository

```bash
git clone https://github.com/vishakha2121/gemini-semantic-extractor.git
```

### Recommended Repository Practices

- Maintain a clean folder structure.
- Use meaningful commit messages.
- Keep sensitive configuration outside version control.
- Include screenshots in the documentation.
- Update the README when features change.
- Maintain an appropriate `.gitignore`.
- Add tests for important functionality.

---

## 24. Screenshots and Demonstration

Screenshots can be added to the repository to demonstrate the application interface.

Recommended screenshot locations:

```text
docs/
└── screenshots/
    ├── dashboard.png
    ├── extraction-interface.png
    ├── entity-results.png
    ├── facts-results.png
    ├── events-results.png
    ├── relationship-graph.png
    ├── temporal-timeline.png
    └── extraction-history.png
```

### Screenshot Preview

Once screenshots are captured, add them using Markdown:

```markdown
![Dashboard](docs/screenshots/dashboard.png)

![Extraction Interface](docs/screenshots/extraction-interface.png)

![Entity Results](docs/screenshots/entity-results.png)

![Relationship Graph](docs/screenshots/relationship-graph.png)

![Temporal Timeline](docs/screenshots/temporal-timeline.png)
```

Only add screenshots of actual implemented application features.

---

## 25. Important Notes

- This project is designed as a practice-level full-stack AI application.
- Gemini performs the AI-powered semantic extraction.
- FastAPI handles backend processing and API communication.
- React provides the interactive frontend.
- SQLite stores documents and extraction results.
- The application does not require local GPU acceleration.
- AI-generated extraction results should be validated before being used in critical applications.
- API availability and model names should be checked against current Google AI Studio documentation.

---

## 26. Conclusion

Gemini Semantic Extractor demonstrates how Generative AI and Natural Language Processing can be combined to transform complex unstructured text into organized and meaningful information.

By integrating Google Gemini with FastAPI, React, SQLAlchemy, and SQLite, the application provides a complete workflow for extracting and visualizing entities, facts, events, relationships, and temporal information.

The project combines AI integration, prompt engineering, backend development, frontend engineering, database management, and structured data processing into one practical application.

Its modular architecture provides a foundation for future enhancements such as multilingual extraction, knowledge graph generation, document intelligence, semantic search, and advanced temporal reasoning.

**Gemini Semantic Extractor — Turning Natural Language into Structured Knowledge.**

---

## Author

**Vishakha Katmore**

AI/ML Engineer | Generative AI | NLP | LLM Applications | Full-Stack Development

GitHub: [@vishakha2121](https://github.com/vishakha2121)

---

## License

This project is intended for educational, learning, and development purposes.

If you choose to distribute the project publicly, consider adding an appropriate open-source license such as the MIT License.