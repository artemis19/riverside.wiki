## Local Deployment

To run the frontend locally, you will just need to run a local web server, like the below, in the `frontend` folder:

```python
python3 -m http.server 9000
```

## Production Deployment

If you wish to host this live on a publicly-accessible web server, please follow the below instructions. This was done using a Let's Encrypt certificate on a Digital Ocean droplet. _Some changes may be needed if using a different CA or deployment method._

You will need to change `ListenAndServe` to `ListenAndServeTLS` in `server/websocket.go` to the following line:

```go
// log.Fatal(http.ListenAndServe(bind, nil))
log.Fatal(http.ListenAndServeTLS(bind, "/etc/letsencrypt/live/www.riverside-vis.dev/fullchain.pem", "/etc/letsencrypt/live/www.riverside-vis.dev/privkey.pem", nil))
```

I then had to change this line in `frontend/static/js/websocket_comms.js` to the following on my public droplet to enable TLS through the Websocket protocol:

```js
// let ws = new WebSocket("ws://localhost:8000/ws")
let ws = new WebSocket("wss://riverside-vis.dev:8000/ws")
```

## Database

I use an ORM to handle database operations with the [GORM libray](https://gorm.io/). The following go dependencies may need to be installed before the server binary will run correctly.

```go
go get -u gorm.io/gorm
go get -u gorm.io/driver/postgres
```

The driver for the database type can be changed depending on your needs or preferences in the `server/database` folder.

For local testing, you can set up a `postgres` Docker instance using the below command:

```sh
docker run -p 5432:5432 -e POSTGRES_USER=viz -e POSTGRES_PASSWORD=password postgres
```

## Riverside Binaries

You can download the latest pre-compiled binaries in the [Releases](https://github.com/artemis19/riverside/releases) section of this Github repository. Instructions for setting up and running the agent and server are located here:

* Agent Wiki: https://github.com/artemis19/riverside/wiki/Agent
* Server Wiki: https://github.com/artemis19/riverside/wiki/Server

Both the server and agent can be compiled from source using the code located in this repository.