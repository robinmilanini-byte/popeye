FROM node:24-slim
WORKDIR /app
COPY package.json package-lock.json /app
RUN npm install
COPY . /app
EXPOSE 80
CMD ["node", "server.js"]
