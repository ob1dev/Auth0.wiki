# Creating Application in Auth0 dashboard

An Auth0 application will represent the Web App (blue box below) and allow use of Auth0 for authentication. 

![Auth0 and Web App](https://github.com/olegburov/Auth0/blob/master/img/Auth0-WebApp.png)

### Step 1 Create Auth0 Application 

To create Auth0 application, log in to Auth0 dashboard and navigate to URL https://manage.auth0.com/. Then go to the section _Applications_ at the right menu. Click the button _+ Create Application_.

![Create Auth0 App](https://github.com/olegburov/Auth0/blob/master/img/Auth0-Init.PNG)

After a new application is created, switch to the tab _Settings_.

### Step 2 Configure Auth0 Application

In the tab _Settings_, you can change such fields as _Name_, _Description_, _Application Logo_ etc. But to move forward we need to configure the fields _Allowed Callback URLs_ and _Allowed Logout URLs_.

In my case I set them as:

* **Allowed Callback URLs**: `https://onegit-webapp.azurewebsites.net/signin-auth0`
* **Allowed Logout URLs**: `https://onegit-webapp.azurewebsites.net, https://onegit-webapp.azurewebsites.net/Home`

![Allowed Callback and Logout URLs](https://github.com/olegburov/Auth0/blob/master/img/Auth0-Settings-01.png)

When you get done with those fields, copy and save values of the following fields. You will need these values for the next step.

* **Domain**: `olegburov.auth0.com`
* **Client ID**: `vRmDy1JB5sN1j6OqyKP5obij6C4s6BcW`
* **Client Secret**: `uhPo80PC1GB3ZJsIzbO61-DDmUjb3W6BNtOZpBeSUmsthosE_9zdrz2GY73OCdTg`

![Domain, Client ID and Client Secret](https://github.com/olegburov/Auth0/blob/master/img/Auth0-Settings-02.png)