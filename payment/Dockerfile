FROM python:3.14
EXPOSE 8080
WORKDIR /app
COPY requirements.txt .
COPY *.py .
RUN pip3 install -r requirements.txt
# CMD ["uwsgi", "--ini", "payment.ini"]
CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]
