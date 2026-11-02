# Md. Shahinur Hasan

**AI Automation · Data Science · Machine Learning**

Electronics and Communication Engineering graduate (KUET, 2026). I build AI-driven automation for enterprise workflows, and data pipelines and machine learning models that hold up on real data.

[![Portfolio](https://img.shields.io/badge/Portfolio-shahinurhasans.github.io-1F6FEB?style=flat-square)](https://shahinurhasans.github.io/port_folio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Md.%20Shahinur%20Hasan-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/md-shahinur-hasan-84b635360/)
[![Email](https://img.shields.io/badge/Email-shahinhasanronys%40gmail.com-444444?style=flat-square&logo=gmail&logoColor=white)](mailto:shahinhasanronys@gmail.com)
[![Blog](https://img.shields.io/badge/Blog-NeuralScript-444444?style=flat-square)](https://shahinhasanronys-blog.vercel.app)

Bangladesh · Open to roles in automation engineering, data science and machine learning

---

## Profile Summary

Early-career engineer working where automation meets data. At Kontoor Brands I built a Microsoft Copilot Studio and Power Automate pipeline that reviews factory electrical-safety evidence. It cut review time per checkpoint by about 83% at over 90% agent accuracy, with a human reviewer approving every result. Outside work I build end-to-end machine learning pipelines, compete in Kaggle competitions, maintain an open-source Python package on PyPI, and have published at an IEEE conference.

---

## Experience

**Summer Intern, Electrical Safety & AI Automation (Full-time)**
Kontoor Brands, Inc. · Jul 2026 – Jan 2027

- **Electrical-safety evidence review:** Built an end-to-end pipeline on Copilot Studio and Power Automate for factory Corrective Action Plan (CAP) audits. It loads Smartsheet records into Excel, packages multilingual SharePoint evidence into one PDF per checkpoint, and runs a Copilot agent grounded in an electrical-safety checkpoint knowledge base, with reflection and tone passes, to assign one of five statuses with remediation comments. Reviewer-verified results return to Smartsheet through Data Shuttle, within company DLP and AI policy.
- **Impact:** Reduced evidence review time by about 83% per checkpoint, from roughly 5 minutes to under 1 minute, at 90%+ agent accuracy, scaled for 111 factories.
- **Executive Inbox Agent:** Built a Copilot Studio and Power Automate agent that triages a VP's Outlook inbox. It filters noise, retrieves context from earlier correspondence and calendar events, classifies each message as Respond, Delegate or FYI, sets priority and deadlines, and drafts replies. Teams approval cards and a SharePoint audit log keep a human in the loop, so no message is sent without explicit approval.

---

## Technical Skills

| Area | Tools and methods |
| --- | --- |
| **Automation** | Power Automate, Copilot Studio, SharePoint, Smartsheet and Data Shuttle, Outlook and Teams (Adaptive Cards, Approvals), Excel |
| **Data science and ML** | pandas, NumPy, scikit-learn, XGBoost, Optuna, PyTorch, TensorFlow, Matplotlib; feature engineering, model evaluation |
| **Generative AI** | LLM agents (tool use, planning, reflection), RAG, embeddings, vector search, LangChain, MCP, prompt engineering |
| **Data engineering and MLOps** | SQL, MySQL, MongoDB, Redis, FAISS, Apache Arrow, Docker, MLflow, DVC, DagsHub, AWS (EC2, S3), Git |
| **Languages** | Python, SQL, C, C++, JavaScript |

---

## Selected Projects

### Automation

| Project | Summary | Stack |
| --- | --- | --- |
| [Electrical Safety Reviewer Agent](https://github.com/Shahinurhasans/Electrical-Safety-Reviewer-Agent) | Reviews factory CAP electrical-safety evidence against checkpoint criteria and syncs reviewer-verified statuses back to Smartsheet | Copilot Studio, Power Automate, SharePoint, Smartsheet |
| [Executive Inbox Agent](https://github.com/Shahinurhasans/Executive-Inbox-Agent) | Human-in-the-loop email triage with Teams approval cards and a SharePoint audit trail; never sends without approval | Copilot Studio, Power Automate, Outlook, Teams |

### Data Science and Machine Learning

| Project | Summary | Stack |
| --- | --- | --- |
| [Threat-Lens](https://github.com/Shahinurhasans/Threat-Lens) | End-to-end network-security ML pipeline: MongoDB ingestion, schema and drift validation, experiment tracking, containerised deployment | Python, MongoDB, MLflow, DagsHub, Docker, AWS |
| [TensorFrame](https://github.com/Shahinurhasans/TensorFrame) | Arrow-backed DataFrames with native tensor columns and a PyTorch DataLoader bridge; [published on PyPI](https://pypi.org/project/tensorframe/) | Python, Apache Arrow, pandas, PyTorch |
| [Multimodal Crack Detection](https://github.com/Shahinurhasans/Multimodal-Crack-Detection) | Concrete crack severity classification that fuses ResNet50 image features with mel-spectrogram audio features through gated attention | PyTorch, ResNet50, CNN |
| [Multi-Document RAG Assistant](https://github.com/Shahinurhasans/Multi-Document-RAG-Assistant) | Question answering across multiple PDFs with vector retrieval and conversational memory | LangChain, Gemini, FAISS, Streamlit |
| [Intent-Based Search](https://github.com/KaziShawon/hackathon-poridhi-gradient) | Hybrid BM25 and dense retrieval with Redis caching; team project at the Poridhi.io AI Engineering Hackathon | Sentence-Transformers, FAISS, BM25, Redis |

---

## Competitions

- **Aura Calibration-Free EMG Challenge (Kaggle, 2026):** Gesture recognition from wearable EMG and motion sensors that generalises to unseen participants; 0.868 public macro F1 after benchmarking 23 approaches.
- **Name That LLM (Kaggle, 2026):** 18-way attribution of text to frontier language models under unseen prompts; prompt clustering reached an adjusted Rand index of 0.97.
- **Enveda CASMI 2026 (Kaggle):** Molecule identification from tandem mass spectra, combining a fingerprint transformer trained from scratch with spectral retrieval (PyTorch, RDKit).
- **Gemma 4 Developer Agent (Google and Kaggle, 2026):** Budget-aware software-engineering agent for repository navigation, issue reproduction and patch generation (Google ADK, Gemma 4, vLLM).
- **Finalist, Bangladesh Blockchain & AI Olympiad (BCOLBD 2026):** [Rx-Guard](https://github.com/Shahinurhasans/RX-GAURD), prescription verification on Hyperledger Fabric with an antibiotic appropriateness model.
- **16th Place, DU AI Challenge:** RMEDU Student Club, University of Dhaka.

---

## Research and Publications

- **IEEE QPAIN 2026:** [Graph-Based Approaches to Social Network Analysis: Pinpointing Central Nodes](https://doi.org/10.1109/QPAIN69676.2026.11546297). Combines graph centrality metrics with graph neural networks (GraphSAGE, GAT) to find influential nodes; up to 0.9992 AUC.
- **Under review:** Continual heterogeneous graph learning for incremental cyberattack classification on blockchain.
- **B.Sc. thesis:** PhysioRobustNet, adversarially robust ECG arrhythmia classification.

---

## Education

**B.Sc. in Electronics and Communication Engineering**
Khulna University of Engineering & Technology (KUET) · 2020 – 2026
CGPA 3.69 / 4.00 · Dean's Award (2023) · Member, software sub-team, KUET Mars Rover

---

## Certifications

- **Agentic AI:** DeepLearning.AI, Coursera ([verify](https://www.coursera.org/account/accomplishments/verify/6Y5PB94QAW4A))
- **Supervised Machine Learning** and **Advanced Learning Algorithms:** DeepLearning.AI and Stanford Online, Coursera
- **Neural Networks and Deep Learning:** DeepLearning.AI, Coursera
- **AI Safety and Ethics** and **Introduction to Python:** DataCamp

---

## Contact

The quickest way to reach me is by email at [shahinhasanronys@gmail.com](mailto:shahinhasanronys@gmail.com). My full CV is on my [portfolio](https://shahinurhasans.github.io/port_folio/).
