# **walletwatch**
_**After login and registration you will receive userId**_
1. register user
> axios 
```
const data = {
     username: username,
     password: password,
     email: email
};

axios.post(serverUrl +'/api/users/register', data)
        .then(response => {
          console.log('Response:', response.data);
        })
        .catch(error => {
          console.error('Error:', error.response ? error.response.data : error.message);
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
axios.post(url+'/api/users/login', data)
  .then(response => {
    console.log('Response:', response.data); // Log the response data
  })
  .catch(error => {
    console.error('Error:', error.response ? error.response.data : error.message); // Log any error
});
```
