# Category
**To interact with category you need userId received after  [Login / Register](https://github.com/atharvyadav96k/walletwatch-server/wiki/User-Register-and-Login)**
1. Get all Categorys: 
```
axios.get(url+`/api/users/category/${userId}`)
.then(response => {
    console.log('Response:', response.data); // Log the response data
})
.catch(error => {
    console.error('Error:', error.response ? error.response.data : error.message); // Log any error
});
```
2. Create Category: 
> axios
```
const data = {
categoryName: "title",
shareable: true/false
}
axios.post(url+`/api/users/category/create/${userId}`, data)
.then(response => {
    console.log('Response:', response.data); // Log the response data
})
.catch(error => {
    console.error('Error:', error.response ? error.response.data : error.message); // Log any error
});
```
3. Edit Category:
>  axios
```
const data = {
categoryName: "title",
categoryId: ,
}
axios.put(url+`/api/users/category/edit/${userId}`, data)
.then(response => {
    console.log('Response:', response.data); // Log the response data
})
.catch(error => {
    console.error('Error:', error.response ? error.response.data : error.message); // Log any error
});
```
4. Delete Cagtegory: 
```
const data = {
categoryId: ,
}
axios.delete(url+`/api/users/category/delete/${userId}`, data)
.then(response => {
    console.log('Response:', response.data); // Log the response data
})
.catch(error => {
    console.error('Error:', error.response ? error.response.data : error.message); // Log any error
});
```