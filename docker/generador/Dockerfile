FROM python:3.11-slim

WORKDIR /app

COPY ../../requirements/generator.txt ./requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

COPY ../../scripts/payment_generator.py .

CMD ["python", "payment_generator.py", "--bootstrap-servers", "kafka:9092", "--topic", "payments"]