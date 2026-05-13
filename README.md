# Hello World FastAPI App

A simple Hello World web API built with [FastAPI](https://fastapi.tiangolo.com/).

## What it does

Returns a JSON response when you visit the root URL:

```json
{"message": "Hello, World!"}
```

## Installation

1. Clone the repository:

```bash
git clone https://github.com/PujaKhandelwal/hello-world-fastapi.git
cd hello-world-fastapi
```

2. Create a virtual environment:

```bash
python3 -m venv venv
```

3. Activate the virtual environment:

```bash
# macOS / Linux
source venv/bin/activate

# Windows
venv\Scripts\activate
```

4. Install dependencies:

```bash
pip install -r requirements.txt
```

## Running the app

```bash
uvicorn hello:app --reload
```

The server will start at **http://127.0.0.1:8000**

## API Endpoints

| Method | URL | Response |
|--------|-----|----------|
| GET | `/` | `{"message": "Hello, World!"}` |
