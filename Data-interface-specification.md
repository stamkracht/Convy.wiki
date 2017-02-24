Convy is backend agnostic. To connect Convy with a specific backen you will need to implement a JS adapter. This adapter needs to adhere to the specification below for communication with Convy. How this converts to the communication with your specific backend is your problem ;-)

## Authentication
The adapter has to manage authentication state. Convy can ask the adapter if the user is authenticated or else redirect to the login screen. 

### register (optional)
If register is not available Convy will hide the screen. 
The adapter will return a promise with either the token or an error
```
Adapter.register(username, password).then((result) => {
  // Should return token based on username and password
  assert(result == { status: 'success', token: 'AUTH_TOKEN' })
}).catch((error) => {
  // Should return error when register failed
  assert(result == { status: 'error', message: 'Password not strong enough' })
})
```

### login
The adapter will return a promise with either the token or an error
```
Adapter.login(username, password).then((result) => {
  // Should return token based on username and password
  assert(result == { status: 'success', token: 'AUTH_TOKEN' })
}).catch((error) => {
  // Should return error when login failed
  assert(result == { status: 'error', message: 'User pass combination not good' })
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

## User
Convy requires a certain user that should be supplied by the adapter.

### getMe
The adapter will return a promise with the current user that is authenticated or an error.
```
Adapter.getMe().then((result) => {
  // Should return object containing the current user like the one below
  assert(result == { status: 'success', user: {
    id: 30,
    firstname: 'Martha', 
    lastname: 'Diaz',
    headline: 'Lead Developer @ Stamkracht',
    profileImage: 'https://profilepicture.jpg',
    email: 'example@example.org',
    phone: '0987654321',
    twitterHandle: 'everybodylovesmartha',
    location: {
      address: 'Oostenburgervoorstraat 72',
      zipcode: '1018 MR',
      city: 'Amsterdam',
      country: 'Nederland',
    }
  }})
  
}).catch((error) => {
  // Should return error
  assert(result == { status: 'error', message: 'Server explosion' })
})
```