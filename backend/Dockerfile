FROM python:3.11-slim

WORKDIR /app

# 安裝系統依賴
RUN apt-get update && apt-get install -y \
    gcc \
    curl \
    && rm -rf /var/lib/apt/lists/*

# 複製需求檔案
COPY requirements.txt constraints.txt ./

# 安裝 Python 依賴（constraints.txt 為 2026-10-28 線上版本的 pip freeze，重建時只更新 Python 本身）
RUN pip install --no-cache-dir -U pip setuptools && \
    pip install --no-cache-dir -c constraints.txt -r requirements.txt

# 複製應用程式
COPY server.py .

# 創建必要的目錄
RUN mkdir -p /app/vrm /app/uploads /app/frontend

# 暴露端口
EXPOSE 5456

# 啟動命令
CMD ["python", "server.py"]
