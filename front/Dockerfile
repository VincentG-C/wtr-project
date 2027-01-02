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
CMD ["npm", "run", "start"]

FROM base AS build
RUN npm run build

FROM nginx:1.30.9-alpine-slim AS prod
WORKDIR /usr/share/nginx/html
COPY --from=build /web/dist/front/browser .
COPY nginx.conf /etc/nginx/templates/default.conf.template
ENV BACKEND_URL=backend