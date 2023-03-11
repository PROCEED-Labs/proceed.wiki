## Development

> _Beware:_ We are using HTTPS with a self-signed certificate for development. This will most likely lead to your browser warning you upon the first start of the frontend. You have to accept that warning and create an exception to continue to the site. The self-signed certificate will also lead to errors when the frontend tries to connect to the other HTTPS endpoints (API, Webpack-Dev-Server, WebSocket and Puppeteer-Server). The easiest way to solve this, is to open all endpoints directly inside the browser and add an exception for every endpoint-certificate combination. For the development this is:
>   - API: https://localhost:33080/ 
>   - WebSocket: https://localhost:33081/
>   - Webpack-Dev-Server (Frontend): https://localhost:33083/
>   - Puppeteer-Server: https://localhost:33084/
>
> This should allow the frontend to connect to the other endpoints in subsequent tries.

#### Hot-Reloading Frontend in Development

You can start the development version of the server with `yarn dev-ms-server`. 
Next to all other endpoints, this also starts two additional [webpack-dev-servers](https://webpack.js.org/configuration/dev-server/) that publish hot-reloading versions of the frontend and the Puppeteer server website with the BPMN modeller. (The backend part (REST API, WebSocket API and Business Logic) is not hot-reloaded and every change requires a restart)

Unfortunately, the webpack-dev-servers require two additional endpoints.
The MS frontend is running on TCP port **33083** and the Puppeteer server website is running on TCP port **33084**. 
URL to the development frontend: https://localhost:33083/ 

The webpack-dev-servers are replacing the main frontend endpoint (33080) and Puppeteer endpoint (33082) during development (they do not replace the WebSocket endpoint). The REST API of the main server (33080) is still used by routing calls for the API to the actual backend endpoint using the [proxy](https://webpack.js.org/configuration/dev-server/#devserverproxy) functionality of the webpack-dev-server.


---
## Build of the MS Server

The server backend, frontend and desktop (electron) version are bundled using webpack. 
While the backend (REST API, WebSocket API and Business Logic) has its own webpack config in `management-system/src/backend/server/webpack.server.backend.config.js`, there is one shared webpack config (`vue.config.js`) for the main frontend Vue files, for the BPMN modeller webpage opened by Puppeteer and for the Electron MS version.
This config is modified to have the correct options selected by setting a MODE ('electron', 'frontend', 'puppeteer') environment variable for the bundling process.

The complete server build consists of bundled backend, frontend and puppeteer page. The build output is in one directory under `/build/management-system/server/`. Additionally, we create a _package.json_ file that contains the dependencies that we cannot bundle with webpack (vm2, puppeteer). After deployment on a host, it is used to install the missing dependencies.

