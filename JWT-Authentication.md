

ju-shared provides the functionality to do authentication with JSON Web Tokens, to understand how it works we have the following documentation

## Content:

* [Main Components](#main-components)
* [How it works](#how-it-works)
  * [Storage](#storage)
    - [Save token](#save-token)
    - [Storage token](#storage-event)
  * [Proxy](#proxy)
  * [Signing Requests](#signing-requests)
  * [Routing Authentication](#routing-authentication)
  * [Refresh Token](#refresh-token)



## Main Components:

Those are the components involved in the JWT functionality:

* **token** : Represents an JWT token and provides some utilities.
* **auth-provider**: Manages the access token(CRUD operations), sign requests and triggers an event when the token is updated.
* **proxy**: Make requests to the Authentication Server
* **refresh-token**: In charge of refreshing the access tokens when is needed it.
* **web-storage**: web storage wrapper, uses localStorage when available, and falls back on cookies. Also triggers an event if there is a change on a web storage key.


***

## How it works?

### Storage  

The storage flow explains how the token is stored in the application

#### Save token  
  
![Save token flow](http://www.hulilabs.com/wp-content/uploads/2016/02/storage-save.png)  

1. When the auth-provider gets a new Token, it updates the token in memory and then saves it in local storage.

2. The web-storage library saves the token in local storage or in a cookie if the browser doesn't support it.


***

#### Storage Event

Each time the access token is updated in the local storage, the app needs to update the token in all the open windows/tabs, this flow keeps the token updated between them.

![storage event](http://www.hulilabs.com/wp-content/uploads/2016/02/storage-event.png)

1. The browser triggers an event when a key is modified in the current domain.
The browser triggers the storage event when it was changed in a different window/tab. It means that the browser doesn't trigger the event in the tab that modified the key.
More info: [https://developer.mozilla.org/en-US/docs/Web/Events/storage](Storage Event)

2. The web-storage is listening any change in the browser storage, if the browser triggers one, the web-storage will trigger a storage Event, works like a wrapper.

3. The AuthProvider is subscribed to the web-storage storage event, so if the event is triggered, the AuthProvider updates the token in memory, and triggers the updatedToken event.


***

## Proxy 

The proxy is a configurable library to make request to the Authentication Server

Before start doing request, the application should have configured all the necessary settings for the Proxy, like the Authentication Server information(API endpoints) and the application key.

Most of the requests follow the same flow, in this example explains how the login request works:

![proxy requests flow](http://www.hulilabs.com/wp-content/uploads/2016/02/proxy-request.png )

1. The app does the login request to the Authentication Server using the proxy.
2. If the credentials are ok, the AuthenticationServer returns a JWT.
3. The proxy calls the updateToken method of the AuthProvider, then the AuthProvider creates/updates the token(check [save token](#save-token))
4. All the proxy requests can be configured to execute app callbacks, in this step if there is callback defined the AuthProvider executes it.
5. The AuthProvider also triggers an event when the access token is updated, called tokenUpdated


***

## Signing requests

Basically to sign a request the application just need to add the Access Token to the request Authorization header

![sign requests](http://www.hulilabs.com/wp-content/uploads/2016/02/sign-requests.png )

1. The app initializes the auth-provider, it must configure the authentication server API, app keys, redirectURL, etc
2. The app initializes the base-proxy and binds the base-proxy with the auth-provider using the defaultBeforeMakingAjaxRequest function, this function is executed in all the ajax requests before doing the request. So all the proxies who inherit from the base-proxy are going to execute an auth-provider function that adds the token to the header if is necessary.

***

## Routing Authentication

If the app uses the ju-mvc framework, on each change of route the app must check if the authentication is valid(is optional can be configured in each route in the routes file).

![routing authentication]( http://www.hulilabs.com/wp-content/uploads/2016/02/middleware.png )

1. The app initializes the auth-provider, it must configure the authentication server API, app keys, redirectURL, etc
2. The app initializes the Middleware service and adds the auth-provider middleware into the route phase 
3. When the current route is changed, the page-manager executes all the defined middlewares for the route phase at the beginning of the handleRoute method, this method is the one in charge of the routing.

When the auth-provider middleware is called by the page-manager, it checks if the route needs a token and if the token is valid:
    * if the token is invalid, the app is redirected to the redirectURL(auth-provider property)
    * if the token is valid, the page-manager continues with the regular flow(execution of the remaining middlewares and handleRoute).

more details about the middleware : [ju-mvc](https://github.com/hulilabs/ju-mvc/wiki/middleware.js)

***

## Refresh Token

The refresh-token.js should be initiliazed just once per app. This process or timeout will be checking if the token should be updated(refreshToken workflow).

![refresh token flow](http://www.hulilabs.com/wp-content/uploads/2016/02/refresh-token.png )

1. Once the refresh-token is initialized, the process:
  * Checks if the current token is valid.
  * Checks the token expiration time, and depending on the remaining time:
    - Sets a timeout to be executed a certain time before the token expiration. (constant: NEEDED_TIME_TO_REFRESH) and goes to step 1 again.
    - Starts the refresh token process(next step).
2. The proxy requests a new token to the Authentication Server then it sends the new token to the auth-provider.
3. The auth-provider updates the token([Check storage documentation](#storage)) and triggers the updatedToken event.
4. The refresh-token is always listening for the tokenUpdated event of the auth-provider, if the event is triggered, the refresh-token service is restarted in order to update the process and start using the new token.