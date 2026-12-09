const { PeerServer } = require('peer');
const PORT = process.env.PORT || 9000;
const MAX = Number(process.env.MAX_CONNECTIONS) || 10;
PeerServer({
  port: PORT,
  path: '/',
  key: 'peerjs',
  concurrent_limit: MAX,
  allow_discovery: false,
  proxied: true,
  corsOptions: { origin: true }
});
console.log('Сервер запущен, порт ' + PORT);
