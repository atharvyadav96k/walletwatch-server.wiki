# **walletwatch**
_**After login and registration you will receive userId**_
1. register user
> axios 
```
const date = {
    username: 'username',
    password: 'password',
    email : 'demo@email.com'
}
axios.post(url+'/register', data)
  .then(response => {
    console.log('Response:', response.data); // Log the response data
  })
  .catch(error => {
    console.error('Error:', error.response ? error.response.data : error.message); // Log any error
});
```
> javascript
```
const date = {
    username: 'username',
    password: 'password',
    email : 'demo@email.com'
}
fetch(url + '/register', {
  method: 'POST', // HTTP method
  headers: {
    'Content-Type': 'application/json', // Sending JSON data
  },
  body: JSON.stringify(data) // Convert JavaScript object to JSON string
})
  .then(response => {
    if (!response.ok) {
      throw new Error('Network response was not ok ' + response.statusText);
    }
    return response.json(); // Parse the JSON response
  })
  .then(data => {
    console.log('Success:', data); 
  })
  .catch(error => {
    console.error('Error:', error);
 });
```
2. Login 
> axios 
```
const date = {
    username: 'username',
    password: 'password',
    email : 'demo@email.com'
}
axios.post(url+'/login', data)
  .then(response => {
    console.log('Response:', response.data); // Log the response data
  })
  .catch(error => {
    console.error('Error:', error.response ? error.response.data : error.message); // Log any error
});
```
> javascript 
```
const date = {
    username: 'username',
    password: 'password'
}
fetch(url + '/login', {
  method: 'POST', // HTTP method
  headers: {
    'Content-Type': 'application/json', // Sending JSON data
  },
  body: JSON.stringify(data) // Convert JavaScript object to JSON string
})
  .then(response => {
    if (!response.ok) {
      throw new Error('Network response was not ok ' + response.statusText);
    }
    return response.json(); // Parse the JSON response
  })
  .then(data => {
    console.log('Success:', data); 
  })
  .catch(error => {
    console.error('Error:', error);
 });
```
