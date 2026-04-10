# Homework 3 web app

## Run locally

```bash
pip install -r requirements.txt
python main.py
```

Open: http://localhost:3000

## Docker

```bash
docker build -t hw3-web-app .
docker run -p 3000:3000 -v $(pwd)/storage:/app/storage hw3-web-app
```
