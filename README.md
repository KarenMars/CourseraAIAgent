# CourseraAIAgent

## Introduction

## Setup
### 1. Create Virtual Environment
Create a virtual environment named `coursera_venv` using [uv](https://github.com/astral-sh/uv):
```bash
uv venv --python 3.11 coursera_venv
```

Activate the virtual environment:
**On macOS/Linux:**
```bash
source coursera_venv/bin/activate
```

**On Windows:**
```bash
coursera_venv\Scripts\activate
```

### 2. Install Dependencies
Install the required packages:
```bash
pip install -r requirements.txt
```

### 3. Configure API Keys
Add your API keys to the `secrets/config.py` file:

```python
ZHIPU_API_KEY = "your-zhipu-api-key-here"
```

## Running the Code
Navigate to the module directory and run the Python scripts:

```bash
cd module_1/code
python customerserviceagent.py
```