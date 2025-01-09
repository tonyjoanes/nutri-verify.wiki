
```mermaid
sequenceDiagram
    participant DC as Data Collectors
    participant API as Web API
    participant DB as Database
    participant PY as Python Services
    participant AI as AI/ML Pipeline
    participant FE as React Frontend

    DC->>API: Fetch research papers from sources
    Note over DC: PubMed, NIH, Clinical trials

    API->>DB: Store raw paper metadata
    API->>PY: Send papers for processing

    PY->>PY: Extract text & structure data
    PY->>AI: Send for analysis
    
    AI->>AI: Process papers
    Note over AI: - Extract claims<br/>- Validate findings<br/>- Cross-reference research
    
    AI->>DB: Store structured findings
    AI->>DB: Store claim validations
    
    FE->>API: Request research data
    API->>DB: Query processed data
    DB->>API: Return results
    API->>FE: Send formatted response
    
    Note over FE: Display research<br/>& validations
```

### 1. Initial Data Collection:  
System connects to research sources (PubMed, NIH databases, clinical trials)
Raw papers and metadata are collected through the C# Web API
Initial metadata is stored in the database


### 2. Data Processing:

Python services handle the raw research data
Extract text content from PDFs/documents
Structure the data into a consistent format
Validate data quality and completeness


### 3. AI/ML Analysis:

Process structured paper data
Extract specific claims and findings
Cross-reference with existing research
Generate evidence-based summaries
Calculate confidence scores for claims


### 4. Storage & Indexing:

Store processed research data
Index for efficient searching
Map relationships between papers
Store extracted claims and validations


### 5. Retrieval & Presentation:

Frontend requests data through API
API queries processed research data
Returns formatted results for display
Shows supporting evidence and contradictions



This sequence ensures that:

Raw research is properly processed and structured
AI/ML analysis adds value by extracting and validating claims
Data is stored in a way that enables efficient retrieval
The frontend can access both raw research and AI-processed insights

