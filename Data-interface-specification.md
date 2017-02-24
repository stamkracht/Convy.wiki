Convy is backend agnostic. To connect Convy with a specific backen you will need to implement a JS adapter. This adapter needs to adhere to the specification below for communication with Convy. How this converts to the communication with your specific backend is your problem ;-)

## Authentication
The adapter has to manage authentication state. Convy can ask the adapter if the user is authenticated or else redirect to the login screen. 

### register (optional)
If register is not available Convy will hide the screen. 
The adapter will return a promise with either the token or an error
```
Adapter.register(username, password).then((result) => {
  // Should return token based on username and password
  result == { status: 'success', token: 'AUTH_TOKEN' }
}).catch((error) => {
  // Should return error when register failed
  result == { status: 'error', message: 'Password not strong enough' }
})
```

### login
The adapter will return a promise with either the token or an error
```
Adapter.login(username, password).then((result) => {
  // Should return token based on username and password
  result == { status: 'success', token: 'AUTH_TOKEN' }
}).catch((error) => {
  // Should return error when login failed
  result == { status: 'error', message: 'User pass combination not good' }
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
  result == { status: 'success', user: {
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
  }}
  
}).catch((error) => {
  // Should return error
  result == { status: 'error', message: 'Server explosion' }
})
```


## Contacts
Contacts should be available throught the adapter

### getContacts
The adapter will return a promise with the contacts of the current user or an error.
```
Adapter.getContacts(offset=0, limit=50).then((result) => {
  // Should return object containing the first 50 contacts of the current user
  result == { status: 'success', contacts: [{
    id: 30,
    firstname: 'Martha', 
    lastname: 'Diaz',
    headline: 'Lead Developer @ Stamkracht',
    profileImage: 'https://profilepicture.jpg',
    lastSeen: 'ISO8601 DATETIME',
    status: 'online',
  }, {
    id: 31,
    firstname: 'Joshua', 
    lastname: 'Torres',
    headline: 'Frontend Developer @ Stamkracht',
    profileImage: 'https://profilepicture2.jpg',
    lastSeen: 'ISO8601 DATETIME',
    status: 'offline',
  }]}
  
}).catch((error) => {
  // Should return error
  result == { status: 'error', message: 'Server explosion' }
})
```


### getContact
The adapter will return a promise with the contact based on the `id`. Very similar to user object except some fields that are only relevant for contacts.
```
Adapter.getContact(id).then((result) => {
  // Should return object containing the first 50 contacts of the current user
  result == { status: 'success', contact: {{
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
    },
    lastSeen: 'ISO8601 DATETIME',
    status: 'online',
  }}
  
}).catch((error) => {
  // Should return error
  result == { status: 'error', message: 'Contact not available' }
})
```

### subscribeToStatusChange
This function accepts a callback that should be triggered by the adapter when a particular contact status changes.
```
const statusChangeSubscription = Adapter.subscribeToStatusChange((id, status) => {
  // Convy will update the status of the contact here
})
// We also want to be able to cancel the subscription like:
statusChangeSubscription.cancel()
```
