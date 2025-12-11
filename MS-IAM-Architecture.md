![Bildschirmfoto_2022-06-18_um_00.38.04](uploads/f64ebfe8e1132bcd3b1a4c5f0c18227b/Bildschirmfoto_2022-06-18_um_00.38.04.png)

> Please note, that this diagram only includes IAM related data flows!

### Communication

#### Browser <> MS Server

- User interaction
- Read & update state from/at MS Server

#### MS Server <> Redis Cache

- Store cookies in Redis Cache after authentication
- Cookie serves as authentication between Browser and MS Server
- Read user session from Redis Cache

#### MS Server <> Open Policy Agent

- Sends contextual information to Open Policy Agent (OPA) on each REST API request to MS Server, so that OPA has enough information to decide if request is allowed or forbidden
- Initial state for OPA is served from MS Server on each deployment
- OPA state is in-memory

> See [Authorization](iam/authorization2) on how authorization works in PROCEED with OPA

#### Open Policy Agent < Cloud Storage

- Poll policies on container startup from Cloud Storage, so that OPA can enforce the policies for authorization

#### MS Server <> Auth0

- Authentication via Authorization Code Flow with PKCE (see following section)
- Get userinfo from Auth0
- Create user at Auth0

## Login (OpenID Connect/Oauth)

![sequence_diagram](uploads/37c623a0069b0c071db6ea5a0f8c7a7a/sequence_diagram.png)

The IAM architecture was built upon multiple premises. On the one hand, the IAM architecture
has to support OpenID Connect and OAuth 2.0 flows. On the other hand, the architecture
has to provide the highest amount of security, by never revealing any confidential information
such as credentials and Access Tokens to the frontend. According to that, the architecture must
support user sessions to temporarily store authentication and authorization data server-side.
The IAM architecture consists of a User Agent, the PROCEED MS Server with an in-memory database, the Authorization Server with a corresponding database and
potentially a directory service that connects to the Authorization Server. This directory
service would be used to import existing user-bases to the Authorization Server.

In the following, the PROCEED MS Server acts as an OAuth 2.0 Client for the Authorization
Server and the Resource Owner acts with a User Agent, which could be a browser or the PROCEED
MS desktop version.

### Step 1

- User clicks on login in the frontend
- User agent invokes a request to `/login` endpoint at the MS Server
- MS Server generates a session for the user and associates a unique session id to a cookie, that is sent to the user agent via `Set-Cookie Header`
- Each subsequent request from the user agent to the MS Server will now include the cookie
- According to that, the MS Server is able to identify the requesting user by the session id

### Step 2

- MS Server then creates a cryptographically-random `code_verifier` and from this generates also a `code_challenge`

### Step 3

- MS Server responds with a redirect URL to the
Authorization Server and includes all relevant parameters for the Authorization Code Flow with PKCE

### Step 4

- User Agent initiates Authorization Code Request with PKCE

### Step 5

- User Agent receives login form from Authorization Server

### Step 6

- User authenticates itself with his username and password

### Step 7 

- Authorization Server responds with a redirect to the callback endpoint at MS Server

### Step 8

- User agent subsequently invokes the request to the specified callback URL at the PROCEED MS including the Authorization Code

### Step 9

- MS Server tries to exchange the Authorization Code against an Access Token, Refresh Token and ID Token with the Authorization Server by making a POST request to token endpoint including Authorization Code, Code Verifier, Client Secret, Client ID
- This communication is completely hidden from the user agent

### Step 10

- Authorization Server validates the request and especially checks if the hashed code verifier computes to the code challenge, to make sure the request came from the correct user agent

### Step 11

- Authorization Server issues Access Token, Refresh Token and ID Token on success
- MS Server saves this information in the user’s server-side session and redirects back to the PROCEED MS
- The user is now able to act as an authenticated user with different
permissions in the PROCEED MS

## Login (Own Login)
## Subsequent Requests
## Logout