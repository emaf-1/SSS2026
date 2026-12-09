FROM python

RUN apt-get update && apt-get install -y --no-install-recommends git && rm -rf /var/lib/apt/lists/*
RUN git clone -b develop https://github.com/mmenapace/SomeBankingApp.git /app

WORKDIR /app/backend
RUN pip install -r requirements.txt "fastapi[standard]"

EXPOSE 8000

CMD ["fastapi", "run", "main.py", "--host", "0.0.0.0", "--port", "8000"]
