An Auth0 API will represent the Web API (green box) and allow use of Auth0 for accepting and responding to protected resource requests made by applications.

![Auth0 and Web App](img/Auth0-WebApi.png)

### Step 1: Create Auth0 API

To create Auth0 API, log in to Auth0 [Dashboard](https://auth0.com/docs/dashboard) at the URL https://manage.auth0.com/. Then go to the section _APIs_ at the right menu. Click the button _+ Create API_.

![Create Auth0 App](img/Auth0-API-Init.png)

After a new application is created, switch to the tab _Scopes_.

### Step 2: Add Auth0 API Scopes

In the tab _Scopes_, add the following scopes for Web API, which will behave as access rights for different actions.

| Name                | Description                   |
| ------------------- | ----------------------------- |
| read:repositories   | View existent repositories.   |
| create:repositories | Create new repositories.      |
| update:repositories | Edit existent repositories.   |
| delete:repositories | Delete existent repositories. |

![Create Auth0 App](img/Auth0-API-Scopes.png)

After scopes are created, switch to the tab _Settings_.

### Step 3: Copy Auth0 API Identifier

In the tab _Settings_, copy and save value of the field `Identifier`. You will need it for the next step.

* **Identifier**: `https://onegit-webapi.azurewebsites.net/api/`

![Domain, Client ID and Client Secret](img/Auth0-API-Settings.png)

## What's next?

[[Setting up ASP.NET Core WebApi]]