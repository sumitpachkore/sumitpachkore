## Hi, I'm Sumit Pachkore

I build AI applications end to end: Gemini agents and document tools, LLM workflows in n8n, ML on Google Cloud Vertex AI and computer vision that runs on a CPU. In my projects, code checks every model output, and a person approves anything that goes out.

Final-year B.Tech, Computer Science (AI & Analytics), MIT Art, Design and Technology University, Pune · graduating 2027.

**Portfolio:** [black-signal-portfolio.vercel.app](https://black-signal-portfolio.vercel.app) · **Email:** sumitpachkore@gmail.com · **LinkedIn:** [sumitpachkore](https://www.linkedin.com/in/sumitpachkore)

### Projects

The first five have automated tests that run on every push; each badge shows the latest result.

| Project | What it does | Built with |
|---|---|---|
| [Autonomous Business Agent](https://github.com/sumitpachkore/ai-business-agent)<br>[![tests](https://github.com/sumitpachkore/ai-business-agent/actions/workflows/tests.yml/badge.svg)](https://github.com/sumitpachkore/ai-business-agent/actions/workflows/tests.yml)<br>[Watch the demo](https://black-signal-portfolio.vercel.app/work/business-agent-demo.mp4) | Works a small business's inbox with 12 tools for orders, payments, meetings and replies. Code checks every action, and anything outgoing waits for a person's approval. 44 tests. | Python, FastAPI, Gemini function calling, SQLite |
| [Intelligent Document Processing](https://github.com/sumitpachkore/document-intelligence)<br>[![tests](https://github.com/sumitpachkore/document-intelligence/actions/workflows/tests.yml/badge.svg)](https://github.com/sumitpachkore/document-intelligence/actions/workflows/tests.yml)<br>[Watch the demo](https://black-signal-portfolio.vercel.app/work/document-intelligence-demo.mp4) | Reads GST invoices from PDFs, scans and photos into JSON, then runs 12 rule checks: totals, GST split, GSTIN check digit, dates and duplicates. 54 tests. | Python, FastAPI, Gemini structured outputs, pdfplumber |
| [Lanewatch: Traffic Monitoring](https://github.com/sumitpachkore/ai-traffic-monitor)<br>[![tests](https://github.com/sumitpachkore/ai-traffic-monitor/actions/workflows/tests.yml/badge.svg)](https://github.com/sumitpachkore/ai-traffic-monitor/actions/workflows/tests.yml)<br>[Watch the demo](https://black-signal-portfolio.vercel.app/work/traffic-monitoring-demo.mp4) | Counts vehicles by direction and type, junction turns and congestion from video on a CPU, with a tracker written from scratch. Matched all 11 hand-counted vehicles on the test clip. 33 tests. | Python, YOLOX, ONNX Runtime, OpenCV, FastAPI, Docker |
| [AI Business Intelligence Analyst](https://github.com/sumitpachkore/ai-bi-analyst)<br>[![tests](https://github.com/sumitpachkore/ai-bi-analyst/actions/workflows/tests.yml/badge.svg)](https://github.com/sumitpachkore/ai-bi-analyst/actions/workflows/tests.yml)<br>[Watch the demo](https://black-signal-portfolio.vercel.app/work/business-intelligence-demo.mp4) | Answers sales questions in plain English with a chart and key numbers. Gemini's SQL must pass a read-only check before it runs. 47 tests. | Python, FastAPI, Gemini, SQLite, sqlglot |
| [AI Film Director](https://github.com/sumitpachkore/ai-film-director)<br>[![tests](https://github.com/sumitpachkore/ai-film-director/actions/workflows/tests.yml/badge.svg)](https://github.com/sumitpachkore/ai-film-director/actions/workflows/tests.yml)<br>[Watch the demo](https://black-signal-portfolio.vercel.app/work/ai-film-director-demo.mp4) | Turns a screenplay into a stripboard, production bible, storyboard shot lists and image/video prompts, with 7 continuity checks. Built during my Genipix AI internship. 53 tests. | Python, FastAPI, Gemini structured outputs |
| [Market Intelligence](https://github.com/sumitpachkore/market-intelligence-n8n) | An n8n workflow: AI agents find competitors and gather daily news, then LLM steps rate the business risk, send email alerts and log each run to Google Sheets. | n8n, OpenAI, SerpAPI, NewsAPI |

### Experience

- **Intern, Genipix AI** (Jul – Dec 2026): built AI Film Director; worked on prompt engineering and AI workflow automation.
- **Intern, IPABOTS** (Jun – Jul 2025): built a support-ticket classification pipeline on Google Cloud Vertex AI. Predictions below 75% confidence go to a retraining queue.

### Tools I use

**AI:** Gemini, OpenAI, Claude API, function calling, structured outputs, AI agents, n8n  
**ML and vision:** scikit-learn, TensorFlow, YOLOX, OpenCV, ONNX Runtime, Pandas, NumPy, Vertex AI  
**Backend and data:** Python, FastAPI, Flask, SQL, SQLite, PostgreSQL, MySQL, BigQuery  
**Engineering:** Git, GitHub Actions, pytest, Docker, GCP, AWS
