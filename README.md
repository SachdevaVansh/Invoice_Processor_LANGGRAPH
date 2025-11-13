# 📄 Invoice Processor — LANGGRAPH

- A lightweight, end-to-end Invoice Processing Pipeline built using Python and LangGraph.

This project extracts structured data from invoices, converts it into clean JSON, and stores it in a SQLite database for downstream analytics or financial workflows.

🚀 Features

✔ Upload & parse invoices (PDFs / scanned docs)
✔ Structured JSON output (processed.json)
✔ SQLite database storage for persistent record-keeping
✔ Jupyter Notebook workflow for clarity & experimentation
✔ Modular architecture — easy to extend for OCR, API integration, dashboards

🧱 Project Structure
Invoice_Processor_LANGGRAPH/
│
├── pipeline/
│   ├── main.py                  # ETL + data processing logic
│   ├── invoice_parser.py        # LangGraph / parsing logic
│   ├── database.py              # SQLite DB setup & storage
│   └── utils.py                 # Helpers & validation
│
├── data/
│   ├── sample_invoices/         # Example invoice files
│   └── processed.json           # Final extracted output
│
├── notebooks/
│   ├── Invoice_Processing.ipynb # Step-by-step notebook
│
├── README.md
└── requirements.txt


(Folder names can be updated based on your repo—but this layout matches a clean, scalable structure.)

### 🔧 Technologies Used

- Python 3.10+

- LangGraph – workflow & parsing logic

- SQLite – light database for storing invoice info

- Jupyter Notebook – exploration & demonstration

- JSON – standardized output format

### 🛠️ How It Works

1️⃣ Input

- Drop invoices (PDF/scanned images) into data/sample_invoices/.

2️⃣ Processing

- Invoices are parsed using LangGraph logic

Fields extracted include:

- Vendor name

- Invoice number

- Date

- Line items

- Amounts

- Taxes

- Total payable

---> Output stored as a structured JSON object

3️⃣ Output

A clean, machine-readable file is generated:

- data/processed.json

4️⃣ Database Storage

The extracted data is pushed into a SQLite database:

- invoice_records.db


This enables reporting, KPI generation, and dashboard connections (e.g., Power BI, Tableau).

📊 Example Use Cases

Automating invoice entry for finance teams

Vendor analytics & cost trend analysis

Building an Accounts Payable dashboard

Integrating invoice data into ERP workflows

Extracting structured data from scanned financial docs

▶️ Getting Started

Clone the repo
```bash
git clone https://github.com/SachdevaVansh/Invoice_Processor_LANGGRAPH.git
cd Invoice_Processor_LANGGRAPH
```

Install dependencies
```bash
pip install -r requirements.txt
```
Run the main pipeline
```bash
python pipeline/main.py
```
Or explore via Jupyter Notebook
```bash
jupyter notebook notebooks/Invoice_Processing.ipynb
```
🧩 Roadmap / Future Enhancements

🔍 Add OCR with Tesseract / EasyOCR

🤝 Add LangChain RAG for vendor-specific formats

📦 Create a REST API using FastAPI for invoice upload

📊 Build a Power BI dashboard on top of SQLite

🐳 Dockerize the entire pipeline

🌩️ Deploy on AWS Lambda / EC2

🤝 Contributing

Feel free to open issues or submit PRs if you’d like to improve this project!

⭐ Support

If you find this project useful:
⭐ Star the repo
🔗 Share it
🗣️ Reach out for collaboration
