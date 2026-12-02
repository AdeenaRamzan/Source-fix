FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    SOURCEFIX_DB_PATH=/data/suppliers.db

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app ./app
RUN groupadd --system sourcefix \
    && useradd --system --gid sourcefix sourcefix \
    && mkdir -p /data \
    && cp app/data/suppliers.db /data/suppliers.db \
    && chown -R sourcefix:sourcefix /app /data

USER sourcefix

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/api/health', timeout=3).close()"

CMD ["python", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
