# 面试录音分析系统

基于 AI 的面试录音分析平台，能够自动转录面试音频、提取问答对，并生成包含评分、优劣势分析和改进建议的综合面试评估报告。

## 功能特性

- **语音转录**：基于 FunASR SenseVoice 模型，配合 VAD（语音活动检测）实现自动语音转文本
- **面试问答提取**：利用大模型从转录文本中提取面试官问题和候选人回答
- **答题分析**：为每道面试题生成参考答案和详细分析（考点分析、答题思路、回答评价、评分）
- **面试评估**：提供整体评分、优势、不足和改进建议
- **报告生成**：输出结构化的 Markdown 面试复盘报告
- **Web 界面**：基于 Streamlit 的前端，支持上传录音、查看分析进度和浏览结果
- **REST API**：基于 FastAPI 的后端接口，支持程序化访问
- **持久化存储**：MySQL 数据库存储面试记录和分析结果

## 系统架构

系统采用 **LangGraph** 多节点流水线，包含 7 个处理阶段：

```
语音切分 → 语音转文本 → 文本整理 → 提取面试题 → 生成参考答案 → 面试评估建议 → 生成 Markdown 报告
```

| 节点 | 说明 |
|------|------|
| `split_voice_node` | 将长音频按 60 秒（5 秒重叠）切分为多个片段 |
| `voice_to_text_node` | 使用 SenseVoice 模型将每个音频片段转为文本 |
| `voice_text_arrange_node` | 合并整理所有文本片段为完整转录稿 |
| `extract_interview_topic_node` | 利用大模型从转录稿中提取问答对 |
| `offer_sample_answer_node` | 为每道题生成参考答案和分析 |
| `offer_interview_advice_node` | 生成整体面试评估和评分 |
| `generate_markdown_node` | 生成最终 Markdown 报告 |

## 技术栈

| 组件 | 技术 |
|------|------|
| 工作流引擎 | LangGraph + LangChain |
| 大语言模型 | DeepSeek（可通过 `.env` 配置） |
| 语音识别 | FunASR（SenseVoiceSmall） |
| VAD 模型 | speech_fsmn_vad_zh-cn-16k-common-pytorch |
| 后端 API | FastAPI + Uvicorn |
| 前端界面 | Streamlit |
| 数据库 | MySQL + SQLAlchemy |
| 音频处理 | PyDub |

## 项目结构

```
interview_voice_project/
├── __001__langgraph_more_node/     # LangGraph 工作流流水线
│   ├── nodes/                      # 处理节点（7 个阶段）
│   ├── agent_state.py              # 图状态定义
│   ├── langgraph_agent.py          # 图构建与入口
│   └── graph.jpg                   # 可视化工作流图
├── __002__db_helper_parse/         # 数据库层
│   ├── model/                      # SQLAlchemy ORM 模型
│   └── db_helper.py                # 数据库辅助工具
├── __003__fastapi/                  # FastAPI 后端
│   ├── langgraph_fastapi.py        # API 接口定义
│   ├── langgraph_fastapi_run.py    # 服务启动脚本
│   └── update_mysql.py             # 实时更新数据库状态
├── __004__auto_run_langgraph/      # 自动处理 Worker
│   └── run_langgraph.py            # 轮询数据库中待处理记录并执行分析
├── __005__streamlit_page/          # Streamlit 前端
│   ├── pages/                      # 页面组件
│   ├── main_streamlit.py           # 应用入口
│   └── main_streamlit_run.py       # 服务启动脚本
├── common/                         # 公共工具
│   ├── config.py                   # 环境变量配置
│   ├── llm.py                      # 大模型客户端
│   ├── voice_model.py              # 语音模型初始化
│   ├── markdown_utils.py           # Markdown 生成工具
│   ├── path_utils.py               # 路径工具
│   ├── time_utils.py               # 日期时间工具
│   └── ouput_graph_utils.py        # 图可视化工具
├── 模型/                            # 预训练模型
│   ├── SenseVoiceSmall/            # 语音识别模型
│   └── speech_fsmn_vad_zh-cn-16k-common-pytorch/  # VAD 模型
└── .env                            # 环境变量配置文件
```

## 快速开始

### 环境要求

- Python 3.10+
- MySQL 8.0+
- FFmpeg（PyDub 音频处理依赖）

### 安装步骤

1. 克隆仓库：

```bash
git clone <repository-url>
cd interview_voice_project
```

2. 安装依赖：

```bash
pip install langgraph langchain langchain-openai fastapi uvicorn streamlit sqlalchemy pymysql pydub funasr python-dotenv tqdm
```

3. 下载预训练模型并放置到 `模型/` 目录：
   - [SenseVoiceSmall](https://github.com/FunAudioLLM/SenseVoice) → `模型/SenseVoiceSmall/`
   - [speech_fsmn_vad_zh-cn-16k-common-pytorch](https://www.modelscope.cn/models/iic/speech_fsmn_vad_zh-cn-16k-common-pytorch) → `模型/speech_fsmn_vad_zh-cn-16k-common-pytorch/`

4. 在 `.env` 中配置环境变量：

```env
# 大模型配置
MODEL_API_KEY=your_api_key
MODEL_BASE_URL=https://api.deepseek.com/v1
MODEL_NAME=deepseek-v4-pro

# 语音模型路径
VOICE_MODEL_PATH=/path/to/模型/SenseVoiceSmall
VOICE_VAD_MODEL_PATH=/path/to/模型/speech_fsmn_vad_zh-cn-16k-common-pytorch

# MySQL 数据库
MYSQL_HOST=localhost
MYSQL_USER=root
MYSQL_PASSWORD=your_password
MYSQL_DATABASE_NAME=interview_voice
```

5. 创建数据库：

```sql
CREATE DATABASE interview_voice CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 启动服务

系统由三个服务组成，需要分别启动：

**1. 启动 FastAPI 后端**（端口 8001）：

```bash
cd interview_voice_project
python -m __003__fastapi.langgraph_fastapi_run
```

**2. 启动 Streamlit 前端**：

```bash
cd interview_voice_project
python -m __005__streamlit_page.main_streamlit_run
```

**3. 启动自动处理 Worker**：

```bash
cd interview_voice_project
python -m __004__auto_run_langgraph.run_langgraph
```

### 使用流程

1. 在浏览器中打开 Streamlit Web 界面
2. 上传面试录音文件（支持 `.m4a`、`.wav`、`.mp3` 等格式）
3. 填写面试元信息（候选人姓名、公司、岗位、面试日期）
4. 系统将在后台自动处理录音
5. 查看生成的面试复盘报告，包含评分和改进建议

## API 接口

| 方法 | 接口 | 说明 |
|------|------|------|
| `GET` | `/interview_records` | 获取所有面试记录 |
| `GET` | `/get_interview_records_by_record_id` | 根据 ID 获取指定记录 |
| `POST` | `/add_interview_record` | 上传新的面试录音 |

## 许可证

本项目仅供内部使用，具体许可信息请联系项目负责人。
