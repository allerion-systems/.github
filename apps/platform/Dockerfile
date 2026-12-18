FROM python:3.12-slim
WORKDIR /app
# Stdlib-only app — no pip install needed.
COPY server.py billing.py ./
ENV ALLERION_CRM_DB=/data/crm.db
RUN mkdir -p /data
EXPOSE 8099
# Port comes from $PORT when a PaaS injects it (Render); defaults to 8099 (compose).
CMD ["python3", "server.py", "--host", "0.0.0.0"]
