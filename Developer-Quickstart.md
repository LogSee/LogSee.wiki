1) Install Node

2) Install the below dependencies

```
$ npm install express
$ npm install body-parser
$ npm install sequelize
$ npm install mysql2
$ npm install request
$ npm install mysql    (Optional if you intent to re-create sequelize models with autogenModels.js)
```

3. Run the client or server

    `node /LogSee/Client/runClient.js` for the client,

    `node /LogSee/Server/runServer.js` for the server.

Be sure to edit the `/LogSee/Client/config.json` and `/LogSee/Server/config.json` with appropiate values.