FROM python:3.14
EXPOSE 8080
WORKDIR /app
COPY requirements.txt .
COPY *.py .
RUN pip3 install -r requirements.txt
ENV CART_HOST="cart"\
    CART_PORT="8080" \
    USER_HOST="user" \
    USER_PORT="8080" \
    AMQP_HOST="rabbitmq" \
    AMQP_PORT="5672" \
    AMQP_USER="roboshop" \
    AMQP_PASS="roboshop123"
# CMD ["uwsgi", "--ini", "payment.ini"]
CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]
