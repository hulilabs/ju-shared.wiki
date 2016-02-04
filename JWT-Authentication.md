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
<br />
<br />
<br />
#### Save token
<br />
<br />
<br />
![Save token flow](http://www.hulilabs.com/wp-content/uploads/2016/02/storage-save.png)
<br />
1. When the auth-provider gets a new Token, it updates the token in memory and then saves it in local storage.
2. The web-storage library saves the token in local storage or in a cookie if the browser doesn't support it.
<br />
<br />
<br />
#### Storage Event
<br />
<br />
<br />
Each time the access token is updated in the local storage, the app needs to update the token in all the open windows/tabs, this flow keeps the token updated between them.
<br />
<br />
<br /> 
![storage event](http://www.hulilabs.com/wp-content/uploads/2016/02/storage-event.png)
<br />
1. The browser triggers an event when a key is modified in the current domain.
The browser triggers the storage event when it was changed in a different window/tab. It means that the browser doesn't trigger the event in the tab that modified the key.
 
More info: [https://developer.mozilla.org/en-US/docs/Web/Events/storage](Storage Event)

2. The web-storage is listening any change in the browser storage, if the browser triggers one, the web-storage will trigger a storage Event, works like a wrapper.
3. The AuthProvider is subscribed to the web-storage storage event, so if the event is triggered, the AuthProvider updates the token in memory, and triggers the updatedToken event.


***

