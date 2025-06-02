# Design Requirements

## 1. Functional requirements

### **Automated pitch deck upload and analysis**
- Users can upload startup pitch decks (in PDFs) via a web interface.
- The system automatically extracts key company data from the PDFs.

### **Interactive Multi-Agent analysis dashboard**
- Users can initiate a full analysis for each uploaded deck.
- The system displays outputs from specialised LLM-powered agents:
  - Technical Due Diligence  
  - Founder Profiling  
  - Competitive Intelligence  
  - Market Sizing  
  - Financial Analysis  
  - Risk Assessment  

### **Hybrid context retrieval**
- Each agent uses both local document data and live web search results.

### **Investment memo generation**
- The system produces a structured, human-readable investment memo for each startup.
- Memos can be viewed in the browser and generated as PDF.

### **Results storage and retrieval**
- Users can access, view, and download past memos via the web interface?

---

## 2. Non-Functional Requirements

### **Usability & Accessibility**
- Simple, intuitive, and responsive UI.
- Follows accessibility standards (contrast, keyboard navigation, screen reader support).

### **Performance**
- Decks processed and results returned within 5 minutes under typical conditions.

### **Reliability & Robustness**
- UI displays progress/status clearly.
- Handles failures gracefully with user-friendly messages.

### **Security**
- Uploaded documents are private and secure.
- API keys and credentials are never exposed to frontend.

### **Extensibility**
- Easy to add new agents or modules.
- Frontend supports new result types with minimal changes.

---

## 3. Technical Requirements

### **Frontend**
- Built using Flask + UI library.
- Supports PDF upload, progress updates, and dynamic results display.

### **Backend**
- Python 3.10+
- Uses FastAPI or Flask for APIs.
- Integrates multi-agent system, hybrid retrievers, and report generation.
- Supports async/background LLM and web search tasks.

### **Core libraries**
- `langchain-openai`  
- `crewai`  
- `chromadb`  
- `pdfplumber`  
- `requests`  
- `beautifulsoup4`  
- `googlesearch-python`  
- `pydantic`  
- `pytest`  

### **Deployment**
- Docker support
- MacOS server

---

## 4. Data & Input Requirements
- **Input:** PDF file (max 5MB per upload)  
- **Output:** Investment memo (web & PDF), JSON result

---

## 5. User Stories

- _As a VC analyst_, I want to upload a pitch deck and get a detailed investment memo in minutes.  
- _As a user_, I want to see analysis progress and each agent’s results as soon as available.  
- _As a manager_, I want to download memos and review the AI’s analysis logic.

---

## 6. Accessibility & Usability
- Clear feedback on upload, progress, and results.
- All features support keyboard navigation and screen readers.

---

## 7. Security & Privacy
- Uploads and outputs are private by default.
- API credentials are server-only.
- Web scraping follows legal and ethical standards.

---

## 8. Scalability & Future-Proofing
- Scales to more users and larger documents.
- Easy to add new agent types or frontend features.


