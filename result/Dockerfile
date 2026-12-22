FROM node:18-slim

# add curl for healthcheck
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl tini && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /usr/local/app

# have nodemon available for local dev use (file watching)
RUN npm install --ignore-scripts -g nodemon

COPY package.json package-lock.json ./

RUN npm ci --ignore-scripts && \
 npm cache clean --force && \
 mv /usr/local/app/node_modules /node_modules

COPY docker-compose.test.yml package-lock.json package.json server.js ./
COPY views ./views

ENV PORT=80
EXPOSE 80

USER node
ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["node", "server.js"]
