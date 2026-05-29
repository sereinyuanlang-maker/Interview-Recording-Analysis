# Interview Voice Analysis System

An AI-powered interview recording analysis platform that automatically transcribes interview audio, extracts Q&A pairs, and generates comprehensive interview evaluation reports with scoring, strengths/weaknesses analysis, and improvement suggestions.

## Features

- **Audio Transcription**: Automatic voice-to-text conversion using FunASR SenseVoice model with VAD (Voice Activity Detection)
- **Interview Q&A Extraction**: LLM-based extraction of interviewer questions and candidate answers from transcribed text
- **Answer Analysis**: Generates reference answers and detailed analysis for each interview question (exam points, answer approach, evaluation, scoring)
- **Interview Evaluation**: Provides overall scoring, strengths, weaknesses, and improvement suggestions
- **Report Generation**: Outputs structured Markdown interview review reports
- **Web UI**: Streamlit-based frontend for uploading recordings, viewing analysis progress, and browsing results
- **REST API**: FastAPI backend for programmatic access
- **Persistent Storage**: MySQL database for storing interview records and analysis results

## Architecture

The system uses a **LangGraph** multi-node pipeline with 7 processing stages:

```
Split Voice → Voice to Text → Text Arrange → Extract Topics → Sample Answers → Interview Advice → Generate Markdown
```

| Node | Description |
|------|-------------|
| `split_voice_node` | Splits long audio into overlapping segments (60s each, 5s overlap) |
| `voice_to_text_node` | Converts each audio segment to text using SenseVoice model |
| `voice_text_arrange_node` | Merges and organizes all text segments into a coherent transcript |
| `extract_interview_topic_node` | Uses LLM to extract Q&A pairs from the transcript |
| `offer_sample_answer_node` | Generates reference answers and analysis for each question |
| `offer_interview_advice_node` | Produces overall interview evaluation and scoring |
| `generate_markdown_node` | Generates the final Markdown report |

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Workflow Engine | LangGraph + LangChain |
| LLM | DeepSeek (configurable via `.env`) |
| Speech Recognition | FunASR (SenseVoiceSmall) |
| VAD Model | speech_fsmn_vad_zh-cn-16k-common-pytorch |
| Backend API | FastAPI + Uvicorn |
| Frontend UI | Streamlit |
| Database | MySQL + SQLAlchemy |
| Audio Processing | PyDub |

## Project Structure

```
interview_voice_project/
├── __001__langgraph_more_node/     # LangGraph workflow pipeline
│   ├── nodes/                      # Processing nodes (7 stages)
│   ├── agent_state.py              # State definition for the graph
│   ├── langgraph_agent.py          # Graph builder and entry point
│   └── graph.jpg                   # Visualized workflow graph
├── __002__db_helper_parse/         # Database layer
│   ├── model/                      # SQLAlchemy ORM models
│   └── db_helper.py                # Database helper utilities
├── __003__fastapi/                  # FastAPI backend
│   ├── langgraph_fastapi.py        # API endpoints
│   ├── langgraph_fastapi_run.py    # Server startup script
│   └── update_mysql.py             # Real-time DB status updates
├── __004__auto_run_langgraph/      # Auto-processing worker
│   └── run_langgraph.py            # Polls DB for pending records and processes them
├── __005__streamlit_page/          # Streamlit frontend
│   ├── pages/                      # Page components
│   ├── main_streamlit.py           # App entry point
│   └── main_streamlit_run.py       # Server startup script
├── common/                         # Shared utilities
│   ├── config.py                   # Environment configuration
│   ├── llm.py                      # LLM client setup
│   ├── voice_model.py              # Voice model initialization
│   ├── markdown_utils.py           # Markdown generation helpers
│   ├── path_utils.py               # Path resolution utilities
│   ├── time_utils.py               # Date/time utilities
│   └── ouput_graph_utils.py        # Graph visualization utility
├── 模型/                            # Pre-trained models
│   ├── SenseVoiceSmall/            # Speech recognition model
│   └── speech_fsmn_vad_zh-cn-16k-common-pytorch/  # VAD model
└── .env                            # Environment variables
```

## Getting Started

### Prerequisites

- Python 3.10+
- MySQL 8.0+
- FFmpeg (required by PyDub for audio processing)

### Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd interview_voice_project
```

2. Install dependencies:

```bash
pip install langgraph langchain langchain-openai fastapi uvicorn streamlit sqlalchemy pymysql pydub funasr python-dotenv tqdm
```

3. Download the pre-trained models and place them in the `模型/` directory:
   - [SenseVoiceSmall](https://github.com/FunAudioLLM/SenseVoice) → `模型/SenseVoiceSmall/`
   - [speech_fsmn_vad_zh-cn-16k-common-pytorch](https://www.modelscope.cn/models/iic/speech_fsmn_vad_zh-cn-16k-common-pytorch) → `模型/speech_fsmn_vad_zh-cn-16k-common-pytorch/`

4. Configure environment variables in `.env`:

```env
# LLM Configuration
MODEL_API_KEY=your_api_key
MODEL_BASE_URL=https://api.deepseek.com/v1
MODEL_NAME=deepseek-v4-pro

# Voice Model Paths
VOICE_MODEL_PATH=/path/to/模型/SenseVoiceSmall
VOICE_VAD_MODEL_PATH=/path/to/模型/speech_fsmn_vad_zh-cn-16k-common-pytorch

# MySQL Database
MYSQL_HOST=localhost
MYSQL_USER=root
MYSQL_PASSWORD=your_password
MYSQL_DATABASE_NAME=interview_voice
```

5. Create the database:

```sql
CREATE DATABASE interview_voice CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### Running the Application

The system consists of three services that need to be started:

**1. Start the FastAPI Backend** (port 8001):

```bash
cd interview_voice_project
python -m __003__fastapi.langgraph_fastapi_run
```

**2. Start the Streamlit Frontend**:

```bash
cd interview_voice_project
python -m __005__streamlit_page.main_streamlit_run
```

**3. Start the Auto-processing Worker**:

```bash
cd interview_voice_project
python -m __004__auto_run_langgraph.run_langgraph
```

### Usage

1. Open the Streamlit web UI in your browser
2. Upload an interview recording (supports `.m4a`, `.wav`, `.mp3`, etc.)
3. Fill in the interview metadata (candidate name, company, subject, date)
4. The system will automatically process the recording in the background
5. View the generated interview review report with scores and recommendations

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/interview_records` | Get all interview records |
| `GET` | `/get_interview_records_by_record_id` | Get a specific record by ID |
| `POST` | `/add_interview_record` | Upload a new interview recording |

## License

This project is for internal use. Please contact the project owner for licensing information.
