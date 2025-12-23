FROM python:3.13-slim

LABEL maintainer="Alex JRC"

WORKDIR /app

COPY requirements.txt student_age.py ./

RUN apt update && apt install -y \
    build-essential \
    python3-dev \
    python-dev-is-python3 \
    libsasl2-dev \
    libldap2-dev \
    libssl-dev \
    && rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir -r requirements.txt

VOLUME ["/data"]

EXPOSE 5000

CMD ["python", "student_age.py"]


