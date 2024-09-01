# Spends
_**To perform operation you will need userId and category**_
1. Get all spends in Category
```
axios.get(url+`/api/users/category/spends/${categoryId}`)
.then(response => {
    console.log('Response:', response.data); // Log the response data
})
.catch(error => {
    console.error('Error:', error.response ? error.response.data : error.message); // Log any error
});
```
2. Create spend
```
const data = {
title: "title",
sharable: ,
description: ,
paymentMethos: online/offline,
}
axios.post(url+`/api/users/category/spends/create/${categoryId}`, data)
.then(response => {
    console.log('Response:', response.data); // Log the response data
})
.catch(error => {
    console.error('Error:', error.response ? error.response.data : error.message); // Log any error
});
```
3. Delete spends
```
axios.delete(url+`/api/users/category/spends/delete/${userId}/${categoryId}`)
.then(response => {
    console.log('Response:', response.data); // Log the response data
})
.catch(error => {
    console.error('Error:', error.response ? error.response.data : error.message); // Log any error
});
```