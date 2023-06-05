the very first build is just 1 file so here is the OG Code



## Code
const http = require('http');

const hostname = '127.0.0.1';
const port = 3010;


});
const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello World');
});

server.listen(port, hostname, () => {
  console.log(`TVii 2 Alpha Loading`);
  console.log(`Server running at http://${hostname}:${port}/`);
});