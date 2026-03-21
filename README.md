# Harishwar R - Portfolio

![Portfolio Preview](placeholder_for_portfolio_image.png)

Welcome to the repository for my personal portfolio website. This repository contains the source code for a highly dynamic, visually stunning, and interactive web portfolio designed to showcase my skills, experience, and projects in AI/ML engineering and competitive programming.

## 🚀 Live Demo

[Insert Link to Live Portfolio Here]

## ✨ Features

-   **Premium Glassmorphism Design:** Deep jewel color palettes with aurora/gradient mesh backgrounds and floating particle effects.
-   **Dynamic Animations:** Holographic tilt shimmer effects on cards, morphing gradient orbs, and animated typing cursors.
-   **Responsive Layout:** Fully optimized for mobile, tablet, and desktop viewing with a hamburger menu for seamless navigation.
-   **Section-Specific Themes:** Distinct color identities for Hero (Deep Space), About (Sapphire Ocean), Skills, Experience, Projects, CP, Awards, and Contact sections.
-   **Interactive Micro-interactions:** Card stagger on load, glowing active links, photo scan line effects, and animated section dividers.

## 🛠️ Technology Stack

-   **HTML5:** Semantic structure and content.
-   **CSS3 (Vanilla):** Advanced styling, CSS variables for design tokens, complex animations (keyframes), flexbox, CSS grid, and SVG filters for noise textures.
-   **JavaScript:** (If applicable in the final build for advanced interactivity, clarify here. The current focus has been heavy CSS enhancements).

---

## 💻 Featured Projects Architecture

Below are the architectural overviews and flowcharts for the key projects featured in my portfolio.

### 1. Offline Resume RAG Chatbot
*Fully offline intelligent resume analysis chatbot powered by RAG. Semantic vector search with FAISS + embedding caching enables conversational Q&A without any cloud dependency.*

**Tech Stack:** Python, LangChain, FAISS, Sentence Transformers, Streamlit

```mermaid
graph TD
    User([User Query]) --> StreamlitUI[Streamlit Interface]
    StreamlitUI --> QueryProcessor[Query Processor]
    
    subgraph Offline RAG Pipeline
        QueryProcessor --> EmbedModel[Sentence Transformers<br/>Embedding Model]
        EmbedModel --> VectorQuery[(Query Vector)]
        VectorQuery --> FAISS[(FAISS Vector Database<br/>Resume Embeddings)]
        FAISS --> Context[Retrieved Context Context]
        Context --> LocalLLM[Local LLM / SLM]
        QueryProcessor --> LocalLLM
    end
    
    LocalLLM --> Response([Chatbot Response])
    Response --> StreamlitUI
```

### 2. Predicting Neonatal Diseases
*ML system to predict neonatal health risks from clinical datasets. Multivariate feature analysis using CNN, RNN, and CNN-LSTM for early-stage risk identification in healthcare.*

**Tech Stack:** Python, Scikit-learn, CNN-LSTM, NumPy, Matplotlib

```mermaid
graph LR
    ClinicalData[(Clinical Dataset)] --> Preprocessing[Data Preprocessing &<br/>Feature Engineering]
    Preprocessing --> TrainSplit{Train/Test Split}
    
    TrainSplit --> |Training Data| MultiModel[Multivariate Model Training]
    
    subgraph Models
        CNN[CNN Model]
        RNN[RNN Model]
        CNNLSTM[CNN-LSTM Hybrid Model]
    end
    
    MultiModel --> CNN
    MultiModel --> RNN
    MultiModel --> CNNLSTM
    
    TrainSplit --> |Test Data| Evaluation[Model Evaluation]
    CNN --> Evaluation
    RNN --> Evaluation
    CNNLSTM --> Evaluation
    
    Evaluation --> Output([Risk Prediction &<br/> 89% F1-Score Metrics])
```

### 3. Career Agent AI
*Agentic AI system for automated career guidance and job opportunity tracking. Multi-step reasoning pipelines with daily automated job discovery at 7:00 AM.*

**Tech Stack:** Python, LangChain, Agentic AI, JavaScript

```mermaid
graph TD
    CronJob((Daily Cron Job<br/>7:00 AM)) --> Trigger[Trigger Workflow]
    
    subgraph Agentic Pipeline
        Trigger --> DiscoveryAgent[Job Discovery Agent]
        DiscoveryAgent --> WebScrapers(Web Scrapers / APIs)
        WebScrapers --> RawJobs[Raw Job Data]
        RawJobs --> ReasoningAgent[Reasoning & Filtering Agent]
        ReasoningAgent --> UserProfile[(User Profile & Prefs)]
        ReasoningAgent --> FilteredJobs[Matched Opportunities]
    end
    
    FilteredJobs --> NotificationSystem[Notification System]
    NotificationSystem --> UserAlert([User Alert/Email])
```

### 4. DataDoc AI
*Intelligent document processing platform using Azure Document Intelligence and NLP pipelines. Extracts structured data from unstructured enterprise documents at scale.*

**Tech Stack:** Python, Azure AI, NLP, LangChain

```mermaid
flowchart LR
    Docs[[Unstructured Documents]] --> Ingestion[Document Ingestion]
    Ingestion --> AzureDI[Azure Document Intelligence]
    
    subgraph Processing Pipeline
        AzureDI --> RawExtracted[Raw Extracted Data]
        RawExtracted --> NLP[NLP Pipeline<br/>Entity Extraction & Cleaning]
        NLP --> LangChain[LangChain Structuring]
    end
    
    LangChain --> StructuredData[(Structured Database)]
    StructuredData --> Downstream[Enterprise Workflows/Downstream Apps]
```

### 5. Hand Gestures Recognition
*Real-time computer vision system for hand gesture recognition using deep learning. Enables natural human-computer interaction through gesture-based control interfaces.*

**Tech Stack:** Python, OpenCV, TensorFlow, CNN

```mermaid
graph TD
    Camera((Webcam Feed)) --> OpenCV[OpenCV Frame Capture]
    OpenCV --> PreprocessCV[Image Preprocessing<br/>Grayscale, Blurring, Thresholding]
    PreprocessCV --> HandDetect[Hand Detection & Contour Extraction]
    HandDetect --> ROI[Region of Interest ROI]
    
    ROI --> CNNInference[TensorFlow CNN Inference]
    CNNInference --> GestureClass([Recognized Gesture Class])
    
    GestureClass --> ActionMap{Action Mapping}
    ActionMap --> UIControl([Control Interface/App])
```

### 6. MoodSync — AI Alarm System
*AI-based mood-adaptive alarm and sleep optimisation system. Research presented at ICCCSS 2025.*

**Tech Stack:** Python, Deep Learning, NLP, TypeScript

```mermaid
graph LR
    UserInput[/User Pre-sleep Input<br/>Text/Voice/] --> NLPEngine[NLP Mood Analysis]
    Sensors[/Sleep Metrics<br/>if applicable/] --> DLEngine[Deep Learning Sleep Pattern Analyzer]
    
    NLPEngine --> StateVector[Current State Vector]
    DLEngine --> StateVector
    
    StateVector --> Optimizer[Optimization Algorithm]
    Optimizer --> AlarmConfig[{Dynamic Alarm Settings<br/>Time, Tone, Volume}]
    
    AlarmConfig --> Activation((Wake Event))
```

---

## 🏃‍♂️ How to Run Locally

If you'd like to run the portfolio locally on your machine to view the code and design in action:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/yourusername/harishwar-portfolio.git
    cd harishwar-portfolio
    ```

2.  **Open the HTML file:** 
    Since this is currently a static HTML/CSS project, you can simply open the `index.html.html` or `Harishwar_Portfolio_Final11.html` file in your preferred web browser.
    
    *Alternatively, for a better development experience, use a local server like the "Live Server" extension in VS Code.*

## 📈 Deployment Options

This portfolio is ready to be deployed. Recommended static hosting platforms:

-   **GitHub Pages:** Best for seamless integration with this repository.
-   **Netlify:** Extremely easy drag-and-drop deployment.
-   **Vercel:** High performance and robust edge network.

## 📄 License

[MIT License](LICENSE) (or mention your preferred license here).
