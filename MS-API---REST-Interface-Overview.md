Currently, the PROCEED Management System provides the following interfaces: HTTP (REST). 

> _Hint:_ the frontend does not anymore communicate with the backend via defined REST API interfaces but instead uses _Next.js Server Components_

The OpenAPI definition is available:
- at `/openapi.json` on a running system
- in our [repo inside the `public` folder](https://github.com/PROCEED-Labs/proceed/blob/main/src/management-system-v2/public/openapi.json)

Since we used the newest version 3.1 of the OpenAPI specification, you need https://editor-next.swagger.io/ to open the definition. For convenience, we also translated it back to version 3.0, which can be opened with [the normal editor](https://editor.swagger.io/):
- at `/openapi-v3.0.4.json` on a running system
- in our [repo inside the `public` folder](https://github.com/PROCEED-Labs/proceed/blob/main/src/management-system-v2/public/openapi-v3.0.4.json)