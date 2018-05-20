An Auth0 API will represent the Web API (green box) and allow use of Auth0 for accepting and responding to protected resource requests made by applications.

![](img/Auth0-WebApi.png)

### Step 1: Create Auth0 API

To create Auth0 API, log in to Auth0 [Dashboard](https://auth0.com/docs/dashboard) at the URL https://manage.auth0.com/. Then go to the section _APIs_ at the right menu. Click the button _+ Create API_.

![](img/Auth0-API-Init.png)

After a new application is created, switch to the tab _Scopes_.

### Step 2: Add Scopes

In the tab _Scopes_, add the following scopes for Web API, which will behave as access rights for different endpoints.

| Name                | Description                   |
| ------------------- | ----------------------------- |
| read:repositories   | View existent repositories.   |
| create:repositories | Create new repositories.      |
| update:repositories | Edit existent repositories.   |
| delete:repositories | Delete existent repositories. |

![](img/Auth0-API-Scopes.png)

After scopes are created, switch to the tab _Settings_.

### Step 3: Copy Identifier

In the tab _Settings_, copy and save value of the field _Identifier_. You will need it for the next step.

* **Identifier**: `https://onegit-webapi.azurewebsites.net/api/`

![](img/Auth0-API-Settings.png)

## Summary

You've now created a Auth0 API, which will protect API endpoints using the _Access Token_. In the following tutorial, you'll learn how to create ASP.NET Core API and configure it to use Auth0.

## What's next?

[[Setting up ASP.NET Core Web API]]