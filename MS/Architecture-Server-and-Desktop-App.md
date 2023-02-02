![PROCEED-Management-System_Architecture](uploads/de42f6bc14a9200e90510dec9d85f0ad/PROCEED-Management-System_Architecture.png)

## MS Server Architecture

### Backend

The backend of the Management System Server is listening on three different endpoints.

#### 1. The Main Frontend Server

The first endpoint uses [Express JS](https://expressjs.com/) offers the frontend files that users of the MS will request with the web browser. It also offers a REST API that allows interaction with the servers state. This endpoint is running on TCP port **33080**.

#### 2. The WebSocket Server

The second endpoint is supposed to handle the use case, that multiple users are working concurrently in collaboration on a process, i.e. editing the same process diagram at the same time. This server uses [socket.io](https://socket.io/) to enable "real-time" communication. It usually offers a bi-directional WebSocket endpoint and just falls back to HTTP communication if a WebSocket connection can not be established (e.g. because of firewalls). The frontend connects to this WebSocket endpoint which allows the frontend to send process updates to the server.Then, the server can send process update events to all other connected clients to keep the process state of all clients consistent. This endpoint runs on TCP port **33081**.

#### 3. The Puppeteer headless Chrome BPMN-JS Server

The third endpoint handles Puppeteer requests. 
This is needed for the collaborative editing: in general, the backend server is the central source of truth for a process diagram, and if multiple clients have different versions of a process in the frontend (because they edited the process in parallel), the server holds the correct process version. So, every client sends its process update events to the server and the server maintains a correct BPMN process. On the server (and also in the frontend), we use the library [bpmn-js](https://bpmn.io/toolkit/bpmn-js/) to modify BPMN diagrams, but this library requires a browser environment to run in. Therefore, we needed a headless browser running on the server. This is enabled by [Puppeteer](https://github.com/puppeteer/puppeteer), which offers a protocol to control Chrome or Chromium. Puppeteer start a headless Chromium and afterwards every process update event, that comes from a client, is forwarded to this headless browser. The process changes are populated into the BPMN diagram and then send back to the server for storing the process persistently.

We decided to create a separate endpoint to host the Puppeteer files, because only _one_ client is allowed to access this endpoint and via a separate port we can easily restrict it to localhost. The endpoint runs on TCP port **33082**.

### Development

> Beware: We are using HTTPS with a self-signed certificate for development. This will most likely lead to your browser warning you upon the first start of the frontend. You have to accept that warning and create an exception to continue to the site. The self-signed certificate will also lead to errors when the frontend [tries to connect to the other HTTPS endpoints (WebSocket and Puppeteer)](https://gitlab.com/dBPMS-PROCEED/proceed/-/wikis/MS/Architecture-Server-and-Desktop-App). The easiest way to solve this, is to open all endpoints directly inside the browser and add an exception for every enpoint-certificate combination. For the development this is https://localhost:33080 and https://localhost:33081.
This should allow the frontend to connect to the other endpoints in subsequent tries.

#### Hot-Reloading Frontend in Development

You can start the development version of the server with `yarn dev-ms-server`. 
Next to all other endpoints, this also starts two additional [webpack-dev-servers](https://webpack.js.org/configuration/dev-server/) that publish hot-reloading versions of the frontend and the Puppeteer server website with the BPMN modeller. (The backend part (REST API, WebSocket API and Business Logic) is not hot-reloaded and every change requires a restart)

Unfortunately, the webpack-dev-servers require two additional endpoints.
The MS frontend is running on TCP port **33083** and the Puppeteer server website is running on TCP port **33084**. 
URL to the development frontend: https://localhost:33083/ 

The webpack-dev-servers are replacing the main frontend endpoint (33080) and Puppeteer endpoint (33082) during development (they do not replace the WebSocket endpoint). The REST API of the main server (33080) is still used by routing calls for the API to the actual backend endpoint using the [proxy](https://webpack.js.org/configuration/dev-server/#devserverproxy) functionality of the webpack-dev-server.


#### Build

The server backend, frontend and desktop (electron) version are bundled using webpack. 
While the backend (REST API, WebSocket API and Business Logic) has its own webpack config in `management-system/src/backend/server/webpack.server.backend.config.js`, there is one shared webpack config (`vue.config.js`) for the main frontend Vue files, for the BPMN modeller webpage opened by Puppeteer and for the Electron MS version.
This config is modified to have the correct options selected by setting a MODE ('electron', 'frontend', 'puppeteer') environment variable for the bundling process.

The complete server build consists of bundled backend, frontend and puppeteer page. The build output is in one directory under `/build/management-system/server/`. Additionally, we create a _package.json_ file that contains the dependencies that we cannot bundle with webpack (vm2, puppeteer). After deployment on a host, it is used to install the missing dependencies.

