# AI-Powered SQL Query Generator

## 🔥 Overview
An intelligent SQL query generation tool powered by DeepSeek-R1 (via Ollama) that converts natural language queries into SQL statements. Built with both a FastAPI REST API and a Gradio web interface, this tool is perfect for developers, data analysts, and database administrators who need to quickly generate SQL queries without writing them manually.

The application demonstrates advanced NLP-to-SQL capabilities, making it ideal for simplifying database interactions, enabling non-technical users to query databases, and accelerating SQL development workflows.

## 🎯 Key Features
- **Natural Language to SQL**: Converts plain English queries into SQL statements
- **Database Schema Support**: Accepts optional database schema for accurate query generation
- **Multiple Database Support**: Compatible with MySQL, PostgreSQL, and other SQL databases
- **Schema-Aware Generation**: Uses provided schema information to generate accurate queries
- **Dual Interface Options**: FastAPI REST API for programmatic access and Gradio web UI for interactive use
- **Local LLM Deployment**: Runs entirely on-premises using Ollama, ensuring data privacy
- **Real-time Processing**: Fast response times for immediate SQL generation

## 🧠 Tech Stack
- **Python 3.x**
- **FastAPI**: High-performance REST API framework
- **Gradio**: Interactive web interface for ML models
- **Ollama**: Local LLM runtime for DeepSeek-R1
- **requests**: HTTP client for API communication

## 🏗️ Architecture / Flow
- User enters a natural language query and optional database schema via Gradio UI or POST request
- Application constructs a prompt with the query and schema information
- Request is sent to local Ollama instance running DeepSeek-R1 model
- LLM generates an SQL query matching the natural language intent
- Generated SQL query is returned to the user
- Error handling ensures graceful degradation if the LLM service is unavailable

## 🚀 Getting Started

### 1️⃣ Prerequisites
- Python 3.8 or higher
- Ollama installed and running locally
- DeepSeek-R1 model downloaded in Ollama

### 2️⃣ Install Ollama and DeepSeek-R1
```bash
# Install Ollama (visit https://ollama.ai for installation instructions)
# Pull the DeepSeek-R1 model
ollama pull deepseek-r1
```

### 3️⃣ Clone the repository
```bash
git clone https://github.com/Gaurav-Ds/ai-sql-generator.git
cd ai-sql-generator
```

### 4️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 5️⃣ Run the application

**Option A: Gradio Web Interface**
```bash
python sql_query_generator.py
```
Then open your browser to the URL shown (typically `http://127.0.0.1:7860`)

**Option B: FastAPI REST API**
```bash
uvicorn app:app --reload
```
API will be available at `http://127.0.0.1:8000`
- API Documentation: `http://127.0.0.1:8000/docs`

### 6️⃣ Usage Examples

**Gradio Interface:**
1. Launch `sql_query_generator.py`
2. Enter a natural language query (e.g., "List all employees in the Sales department")
3. Optionally provide database schema
4. Click submit to generate SQL query

## 📝 Project Structure
```
.
├── app.py                 # FastAPI REST API implementation
├── sql_query_generator.py  # Gradio web interface
├── requirements.txt       # Python dependencies
├── README.md             # Project documentation
└── .gitignore           # Git ignore rules
```

## 🔧 Configuration
- **Ollama URL**: Default is `http://localhost:11434/api/generate`
- **Model**: DeepSeek-R1 (configurable in code)
- **Default Database Type**: MySQL (configurable)

## ⚠️ Security Note
Always review and validate generated SQL queries before executing them on production databases. This tool is for development and learning purposes.

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License
This project is open source and available under the MIT License.

## 👤 Author
**Gaurav-Ds**
- GitHub: [@Gaurav-Ds](https://github.com/Gaurav-Ds)

---

⭐ If you find this project helpful, please consider giving it a star!

