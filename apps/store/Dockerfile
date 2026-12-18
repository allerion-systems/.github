FROM python:3.12-slim
WORKDIR /app
# Stdlib-only server. Products under products/ are zipped on the fly at delivery,
# so the whole app directory is copied in (.dockerignore trims the cruft).
COPY . .
ENV STORE_DB=/data/store.db
RUN mkdir -p /data
EXPOSE 8088
# Port comes from $PORT when a PaaS injects it (Render); defaults to 8088 (compose).
CMD ["python3", "server.py", "--host", "0.0.0.0"]
