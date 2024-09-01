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
