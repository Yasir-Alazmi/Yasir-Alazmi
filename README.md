# Yasir Alazmi

**AI / ML engineer · B.Sc. Artificial Intelligence, University of Hail (expected December 2026) · Saudi Arabia**

I build machine learning systems end to end: training and evaluating models, then putting them behind tested APIs and shipping them. I care most about honest evaluation: every number in the public projects below comes from a committed result file in its repository.

[LinkedIn](https://www.linkedin.com/in/yasir-alazmi) · [Kaggle](https://www.kaggle.com/yasirnalazmi) · [Email](mailto:yasir.alazmi@outlook.sa)

---

## Selected work

### [Skin lesion classification (HAM10000)](https://github.com/Yasir-Alazmi/skin-lesion-classification)
Seven-class dermoscopy classification in PyTorch (timm).
- An ensemble of ImageNet-pretrained ConvNeXt-S models, fine-tuned on HAM10000, reaches **0.819 balanced accuracy** (95% CI 0.783–0.852) on a lesion-grouped held-out test set of 1,503 images. A fine-tuned ViT-B/16 baseline reaches 0.712.
- I retracted an earlier 94.2% accuracy result that could not be reproduced, and re-evaluated with lesion-level splits and bootstrap confidence intervals.
- Training sweeps ran on Kaggle GPUs. Negative results are reported too.
- 74 tests, CI.

### UFUQ: bilingual academic assistant for University of Hail students (team lead)
A retrieval-augmented assistant that answers student questions in Arabic and English from over 150 official university documents, citing the document and page for every answer. I designed and built it, and lead the project team. It is live at [ufuq.space](https://ufuq.space). The code is private for now.
- Hybrid retrieval in PostgreSQL: pgvector HNSW search, re-ranked with full-text search through Reciprocal Rank Fusion. Embeddings are bge-m3, served with Ollama.
- A PDF ingestion pipeline that rejects pages with broken Arabic text and replaces them with proofread OCR transcripts that pass automatic checks.
- A fixed set of 150 questions with known answers (document and page) to catch regressions, and 1,841 backend tests passing in CI.
- A Fastify/TypeScript API and a Next.js web app, deployed with Docker Compose and Nginx on AWS.

### [Hybrid retrieval for RAG: reference implementation](https://github.com/Yasir-Alazmi/hybrid-rag-rbac)
BM25 and dense retrieval fused with Reciprocal Rank Fusion, behind a FastAPI service with role-based access applied inside retrieval.
- On BEIR SciFact (300 queries), the hybrid reaches **nDCG@10 0.679** (BM25 alone: 0.661) and **Recall@100 0.955** (BM25 alone: 0.876).
- 85 tests, Docker, CI. This is a reference implementation and is not deployed.

### [Clinical ML benchmark (NHANES and Framingham)](https://github.com/Yasir-Alazmi/cardiovascular-risk-external-validation)
I compared 11 models on CDC NHANES (n = 10,739 examined adults) using bootstrap confidence intervals and paired tests.
- Regularised logistic regression matched the tree ensembles: ROC-AUC 0.81 on the held-out set, not significantly different from the runner-up, Extra Trees (paired bootstrap p = 0.72).
- External validation on Framingham (n = 4,240) shows the drop under distribution shift: AUC 0.65.
- The repository also includes conformal prediction and a subgroup fairness check.

---

## Skills

| Area | Tools I have used in the projects above |
|---|---|
| Machine learning | Python, PyTorch, timm, scikit-learn, XGBoost, LightGBM, CatBoost, SHAP, OpenCV, pandas, NumPy |
| Evaluation | held-out and group-aware splits, bootstrap CIs, paired tests, calibration, conformal prediction, BEIR retrieval metrics |
| LLM and retrieval | RAG, BM25 plus dense hybrid search, Reciprocal Rank Fusion, pgvector, Ollama, sentence-transformers |
| Backend | FastAPI, Fastify (TypeScript), Next.js, PostgreSQL, SQLite, JWT and role-based access |
| Delivery | Docker, Docker Compose, Nginx, AWS EC2, GitHub Actions, pytest |

**Languages:** Arabic (native), English.

<sub>Some implementation work in these repositories was done with AI coding assistants. I designed it, reviewed it and tested it.</sub>
