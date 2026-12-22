FROM node:24.23.0
WORKDIR /app
COPY package.json .
COPY *.js .
RUN npm install
# ENV MONGO="true" \
#     MONGO_URL="mongodb://mongodb:27017/catalogue"
ENV MONGO="MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD ["node", "server.js"]