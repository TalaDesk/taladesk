FROM node:26-alpine AS build

WORKDIR /src

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

RUN npm run build 

FROM nginx/nginx-unprivileged:stable-alpine

COPY --from=build /src/dist /usr/share/nginx/html 