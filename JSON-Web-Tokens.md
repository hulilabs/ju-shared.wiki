# JSON Web Tokens

ju-shared provides the functionality to do authentication with JSON Web Tokens, to understand how it works we have the following documentation

## Main Components:

Those are the components involved in the JWT functionality:

### token

### auth-provider

### proxy

### refresh-token

### web-storage

## Flows

### Storage  

The storage flow explains how the token is stored in the application

#### Save token

![Save token flow](https://drive.google.com/file/d/0B4vW24tU9CKZVU5kTW1qVk0yXzA/view?usp=sharing)

1. When the auth-provider gets a newToken, it updates the memory token reference and then saves the token in local storage.

2. The web-storage library saves the token in local storage or in a cookie if the browser doesn't support local storage

#### Event

Each time the access token is updated in the local storage for any reason like refreshToken or logout, the app needs to update the token for all the open windows/tabs so this flow keeps updated the token between them.

This process run only on the different tabs of the one where the token was modified.

1. The browser triggers an event when a key for the current domain is modified.

The browser ONLY triggers the storage event when the storage is changed by a different window/tab. 

More info: https://developer.mozilla.org/en-US/docs/Web/Events/storage

2. The web-storage is listening the browser storage event and if there is any change in the access token, it will trigger an storageEvent (like a browser storage event wrapper).

3. The AuthProvider is subscribed to the web-storage storage event, so if the event is triggered, the AuthProvider updates the token and triggers the updatedToken event.