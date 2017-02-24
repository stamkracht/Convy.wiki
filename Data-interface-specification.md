Convy is backend agnostic. To connect Convy with a specific backen you will need to implement a JS adapter. This adapter needs to adhere to the specification below for communication with Convy. How this converts to the communication with your specific backend is your problem ;-)

## Authentication
The adapter has to manage authentication state. Convy can ask the adapter if the user is authenticated or else redirect to the login screen. 

### login
The adapter will return a promise with either the token or an error
```
Adapter.login(username, password).then((result) => {
  // Should return token based on username and password
  // i.e. result == { status: 'success', token: 'AUTH_TOKEN' }
}).catch((error) => {
  // Should return token based on username and password
  // i.e. result == { status: 'error', message: 'User pass combination not good' }
})
```

### isAuthenticated
Returns the current authentication state (managed in adapter) 
```
// Should return true when user is authenticated
Adapter.isAuthenticated()
```

### logout
Adapter has to logout the user
```
// Should return a promise that resolves when user is logged out
Adapter.logout().then(() => {
  // i.e. redirect to login page
})
```