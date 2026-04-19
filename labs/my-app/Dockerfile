FROM node:18-alpine
WORKDIR /app
COPY . .
RUN echo '{"name":"my-app","version":"1.0.0"}' > package.json
RUN echo 'const http = require("http"); const server = http.createServer((req, res) => { res.end("Hello from Docker!"); }); server.listen(3000);' > index.js
EXPOSE 3000
CMD ["node", "index.js"]