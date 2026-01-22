# =========================
# Stage 1 — builder
# =========================
FROM python:3.12-slim AS builder
WORKDIR /app
# COPY requirements.txt .
# RUN pip install --prefix=/install -r requirements.txt
COPY app.py .

# На этом этапе могли бы:
# - ставиться зависимости
# - собираться бинарники
# - компилироваться расширения

# =========================
# Stage 2 — runtime
# =========================
FROM python:3.12-slim
WORKDIR /app
# Копируем только результат из builder-стадии
COPY --from=builder /app/app.py .
# COPY --from=builder /install /usr/local
# COPY app.py .
EXPOSE 8080
CMD ["python", "app.py"]
