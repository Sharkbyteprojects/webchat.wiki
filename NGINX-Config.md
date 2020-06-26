Step by Step

- open `/etc/nginx/conf.d/default.conf`
- replace the content of the file with this [File](https://github.com/Sharkbyteprojects/webchat/blob/master/nginx.conf)
- download the latest release from this app: [DL IT](https://github.com/Sharkbyteprojects/webchat/releases/latest)
- Modify the app.js: replace this ![let port = 80](https://fire-engine-icons.github.io/img-host/shm5643.png) with this `let port = 8080`
- Install deps: `npm i`
- run it: `service nginx start&&node app.js`