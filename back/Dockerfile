FROM node:lts-alpine AS base
WORKDIR /web
COPY package.json .
RUN npm install
COPY . .

FROM base AS dev
RUN adduser -D -g '' elf
RUN chown -R elf /web/src
RUN chown elf /web /web/node_modules
USER elf
CMD ["npm", "run", "dev"]

FROM base AS build
RUN npm run build

FROM base AS prod
CMD ["npm", "start", "prod"]