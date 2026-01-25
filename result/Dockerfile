FROM node:20-slim
WORKDIR /usr/src/app

COPY package*.json ./
RUN npm install --no-cache

COPY . .

ENV PORT=80
EXPOSE 80

CMD ["node", "server.js"]