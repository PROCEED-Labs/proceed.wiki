The Backend of the Management System is listening on three different endpoints.

## 1. The Main Frontend Server

The first endpoint uses [Express JS](https://expressjs.com/) offers the frontend files that users of the MS will request with the web browser. It also offers a REST API that allows interaction with the servers state. This endpoint is running on TCP port **33080**.

## 2. The WebSocket Server

The second endpoint is supposed to handle the use case, that multiple users are working concurrently in collaboration on a process, i.e. editing the same process diagram at the same time. This server uses [socket.io](https://socket.io/) to enable "real-time" communication. It usually offers a bi-directional WebSocket endpoint and just falls back to HTTP communication if a WebSocket connection can not be established (e.g. because of firewalls). The frontend connects to this WebSocket endpoint which allows the frontend to send process updates to the server.Then, the server can send process update events to all other connected clients to keep the process state of all clients consistent. This endpoint runs on TCP port **33081**.

## 3. The Puppeteer headless Chrome BPMN-JS Server

The third endpoint handles Puppeteer requests. 
This is needed for the collaborative editing: in general, the backend server is the central source of truth for a process diagram, and if multiple clients have different versions of a process in the frontend (because they edited the process in parallel), the server holds the correct process version. So, every client sends its process update events to the server and the server maintains a correct BPMN process. On the server (and also in the frontend), we use the library [bpmn-js](https://bpmn.io/toolkit/bpmn-js/) to modify BPMN diagrams, but this library requires a browser environment to run in. Therefore, we needed a headless browser running on the server. This is enabled by [Puppeteer](https://github.com/puppeteer/puppeteer), which offers a protocol to control Chrome or Chromium. Puppeteer start a headless Chromium and afterwards every process update event, that comes from a client, is forwarded to this headless browser. The process changes are populated into the BPMN diagram and then send back to the server for storing the process persistently.

We decided to create a separate endpoint to host the Puppeteer files, because only _one_ client is allowed to access this endpoint and via a separate port we can easily restrict it to localhost. The endpoint runs on TCP port **33082**.

---

> For development, the ports of the endpoint change, [see the documentation](MS-Server;-Development,-Ports-and-Build)
