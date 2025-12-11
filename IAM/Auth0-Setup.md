## Tenant Settings

### General

![Bildschirmfoto_2022-06-18_um_02.03.09](uploads/0a39552f904124278843e2e4bda0e8b5/Bildschirmfoto_2022-06-18_um_02.03.09.png)
![Bildschirmfoto_2022-06-18_um_02.03.36](uploads/7dc175c6f6ad680d69cce4f0ef649894/Bildschirmfoto_2022-06-18_um_02.03.36.png)
![Bildschirmfoto_2022-06-18_um_02.05.55](uploads/cf84e0f1fb7f6fe433874ef278834774/Bildschirmfoto_2022-06-18_um_02.05.55.png)

## Applications

1. Create new application with name `proceed-ms-server`

### Settings

![Bildschirmfoto_2022-06-18_um_02.12.14](uploads/147eafd094687a39790d713e19e0cc3f/Bildschirmfoto_2022-06-18_um_02.12.14.png)
![Bildschirmfoto_2022-06-18_um_02.12.28](uploads/234186d195062ffe1587e6f5b706aad7/Bildschirmfoto_2022-06-18_um_02.12.28.png)
![Bildschirmfoto_2022-06-18_um_02.12.36](uploads/4114a07bb58987cc4494fb34b8e5557c/Bildschirmfoto_2022-06-18_um_02.12.36.png)

### Connections

![Bildschirmfoto_2022-06-18_um_02.22.17](uploads/dce66bcf9bf82ae09448459654a0bb4b/Bildschirmfoto_2022-06-18_um_02.22.17.png)

## APIs

### Settings

![Bildschirmfoto_2022-06-18_um_02.20.41](uploads/69398972e41954484d03c168a93dac06/Bildschirmfoto_2022-06-18_um_02.20.41.png)

### Machine to Machine Applications

![Bildschirmfoto_2022-06-18_um_02.44.20](uploads/f3ffbd5226a0016225a2549b06547514/Bildschirmfoto_2022-06-18_um_02.44.20.png)
- This gives the MS Server the permissions to create, read, update and delete users on the Authorization Server

## Database

1. Create new database with name `PROCEED`

### Settings

![Bildschirmfoto_2022-06-18_um_02.18.08](uploads/0ab1e2a2ef048755ded12b889fa77957/Bildschirmfoto_2022-06-18_um_02.18.08.png)

### Applications

![Bildschirmfoto_2022-06-18_um_02.18.33](uploads/27bc86fe521a59c4e1a9162e8f7cbc2b/Bildschirmfoto_2022-06-18_um_02.18.33.png)

## Branding

### Universal Login

![Bildschirmfoto_2022-06-18_um_02.29.13](uploads/c64671eadf4fcdba6b27c0b69103c3cc/Bildschirmfoto_2022-06-18_um_02.29.13.png)

## Attack Protection

![Bildschirmfoto_2022-06-18_um_02.32.49](uploads/323b963b27362b9a6a072b3419e31200/Bildschirmfoto_2022-06-18_um_02.32.49.png)

### Bot Detection

![Bildschirmfoto_2022-06-18_um_02.30.24](uploads/4d564b6d2c2fde43c82c61624e405d03/Bildschirmfoto_2022-06-18_um_02.30.24.png)

## Rules

1. Add new rule with name `Username as preferred username` and the following code:

```js
function (user, context, callback) {
  user.preferred_username = user.username;
  return callback(null, user, context);
}
```

## Hooks

1. Add new pre user registration hook with name `fill-preferred-username`and the following code:

```js
/**
@param {object} user - The user being created
@param {string} user.tenant - Auth0 tenant name
@param {string} user.username - user name
@param {string} user.password - user's password
@param {string} user.email - email
@param {boolean} user.emailVerified - is e-mail verified?
@param {string} user.phoneNumber - phone number
@param {boolean} user.phoneNumberVerified - is phone number verified?
@param {object} context - Auth0 connection and other context info
@param {string} context.renderlanguage - language used by signup flow
@param {string} context.request.ip - ip address
@param {string} context.request.language - language of the client agent
@param {object} context.connection - information about the Auth0 connection
@param {object} context.connection.id - connection id
@param {object} context.connection.name - connection name
@param {object} context.connection.tenant - connection tenant
@param {object} context.webtask - webtask context
@param {function} cb - function (error, response)
*/
module.exports = function (user, context, cb) {
  var response = {};

  user.preferred_username = user.username;
  response.user = user;

  cb(null, response);
};
```