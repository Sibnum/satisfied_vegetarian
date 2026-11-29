FROM node:21-alpine AS build
WORKDIR /app

COPY package*.json ./

RUN npm install --legacy-peer-deps

COPY . ./

RUN npm run build

RUN npm install -g serve@14

EXPOSE 8000

CMD ["serve", "-s", "build", "-l", "8000"]