# Production Dockerfile for Flask app on Python 3.10
# Uses a non-root user, locks dependencies, and serves via gunicorn

FROM python:3.10-slim AS base
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# Install system deps
RUN apt-get update \
    && apt-get install -y --no-install-recommends build-essential curl \
    && rm -rf /var/lib/apt/lists/*

# Create user and workdir
RUN useradd -m appuser
WORKDIR /app

# Install dependencies first for better caching
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt \
    && pip install --no-cache-dir gunicorn

# Copy application source
COPY . .

# Environment
ENV API_ENDPOINT="http://backend.default.svc.cluster.local" \
    FLASK_APP=app.py \
    PORT=80

# Switch to non-root
USER appuser

# Expose and healthcheck
EXPOSE 80
HEALTHCHECK --interval=30s --timeout=3s --start-period=20s --retries=3 \
  CMD curl -fsS http://127.0.0.1:${PORT}/ || exit 1

# Run with gunicorn for production
# WSGI app is `application` object inside app.py
CMD exec gunicorn --bind 0.0.0.0:${PORT} --workers 2 --threads 4 app:application
