# # **Vector Search Projects — Employee & Book Recommendation Systems**

This repository contains two end-to-end vector search applications built using **ChromaDB**, **SentenceTransformers**, and **Python**.
Both projects demonstrate **RAG-style embedding workflows**, **semantic similarity search**, **metadata filtering**, and **combined query techniques** used in real AI/ML engineering pipelines.

---

## ## 📌 **Projects Included**

### **1. Employee Similarity Search System**

A vector-based search engine that identifies employees most relevant to a natural language query (e.g., *“senior Python developer with leadership experience”*).

### **2. Advanced Book Recommendation System**

A semantic recommendation engine that retrieves books based on themes, descriptions, genre, and metadata filters (e.g., *“magical fantasy adventure books”*).

---

# ## 🚀 Tech Stack

| Component                                     | Purpose                                                               |
| --------------------------------------------- | --------------------------------------------------------------------- |
| **ChromaDB**                                  | Vector database for storing embeddings & performing similarity search |
| **SentenceTransformers – all-MiniLM-L6-v2**   | Embedding model for document vectors                                  |
| **Python 3.11**                               | Implementation language                                               |
| **HNSW (Hierarchical Navigable Small World)** | High-performance kNN vector search                                    |

---

# ## 📂 Project Structure

```
vector-search-projects/
│
├── employee_search/
│   └── similarity_employeedata.py
│
├── book_search/
│   └── books_advanced_search.py
│
└── README.md
```

---

# ## 🧠 Project 1: Employee Similarity Search

The system:

* Embeds rich employee descriptions
* Performs **semantic similarity search**
* Supports **metadata filtering** (department, location, experience)
* Combines **vector search + structured filtering**

### **Example Query:**

> “Python developer with web development experience”

### **The system returns:**

* Ranked employee results
* Distances (semantic relevance score)
* Descriptions + metadata (role, experience, department)

---

# ## 📘 Project 2: Book Recommendation Engine

The system embeds book descriptions combining:

* Title
* Author
* Themes
* Genre
* Setting
* Year

Then performs:

* **Similarity-based book recommendations**
* **Genre filters**
* **Rating-based filters**
* **Combined semantic + metadata queries**

### **Example Query:**

> “Magical fantasy adventure with friendship and courage”

---

# ## 🧰 Features Demonstrated (Important for Recruiters)

✔ Building vector embeddings from structured + unstructured fields
✔ Designing semantic search pipelines
✔ Using ChromaDB collections, metadata, HNSW indexing
✔ Multi-step filtering and ranking
✔ Creating real-world AI search/recommendation applications

---

# ## 🏗 Architecture Diagrams

Below are **Mermaid diagrams** that GitHub will render automatically.

---

## ### **1️⃣ Architecture — Employee Search Project**

```mermaid
flowchart TD

A[Employee Dataset<br>(ID, Role, Skills, Experience, Location)] --> B[Document Builder<br>Combine into text]
B --> C[SentenceTransformer Embedding Model<br>all-MiniLM-L6-v2]
C --> D[ChromaDB Collection<br>employee_collection]

subgraph ChromaDB
D
end

E[User Query<br>Natural Language] --> F[Embed Query]
F --> G[Vector Similarity Search]
G --> H[Metadata Filtering<br>(experience, department, location)]
H --> I[Ranked Results]

D --> G
```

---

## ### **2️⃣ Workflow — Employee Search Execution**

```mermaid
sequenceDiagram
    participant U as User
    participant P as Python Script
    participant M as Embedding Model
    participant DB as ChromaDB

    U->>P: Run similarity_employeedata.py
    P->>DB: Create Collection
    P->>M: Generate embeddings for employees
    M-->>P: Return vectors
    P->>DB: Insert (ids, docs, metadata)

    U->>P: Query: "Python developer..."
    P->>M: Embed query
    M-->>P: Query vector
    P->>DB: Query(n_results=3)
    DB-->>P: Matching employees + distances
    P-->>U: Display sorted results
```

---

# ## 🏗 Architecture — Book Recommendation System

```mermaid
flowchart TD

A[Book Dataset<br>(Title, Author, Description, Themes, Genre, Rating)] --> B[Book Document Builder]
B --> C[SentenceTransformer Embedding Model]
C --> D[ChromaDB Collection<br>book_collection]

E[User Query] --> F[Embed Query]
F --> G[Vector Search]
G --> H[Metadata Filters<br>(Genre, Rating, Year)]
H --> I[Ranked Book Recommendations]

D --> G
```

---

# ## 📚 Workflow — Book Search

```mermaid
sequenceDiagram
    participant User
    participant Python
    participant Model
    participant DB as ChromaDB

    User->>Python: Run books_advanced_search.py
    Python->>DB: Create Collection
    Python->>Model: Embed book documents
    Model-->>Python: Return book embeddings
    Python->>DB: Insert books + metadata

    User->>Python: Query: "magical fantasy adventure"
    Python->>Model: Embed query
    Model-->>Python: Query vector
    Python->>DB: Query(n_results=3)
    DB-->>Python: Matching books
    Python-->>User: Display results
```

---

# ## 📊 Example Outputs

Your terminal outputs include:

### ✔ Semantic similarity results

### ✔ Metadata-only matches

### ✔ Combined filtering + vector search

### ✔ Top-k ranked responses

### ✔ Distance values showing semantic closeness

These demonstrate actual **industry-grade search capabilities**.

---

# ## 🧑‍💻 Author

**Gautham N Vijayan**
Aspiring AI Engineer / ML Engineer
Building intelligent search & retrieval systems using modern vector databases.



Would you like me to add these too?
