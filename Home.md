# scalatra-blog wiki

Scalatra-blog is a very basic blog system written in Scalatra. All communications to it go via AJAX.
For example, to create a post you do (with jQuery from the homepage): `$.post('/api/posts/create', { title: "Title", content: "content" }, (data) => { console.log(data); });`

This wiki is made to list all routes and functions.

---

## Routes

### User

- `POST /api/user/register`  
  **Parameters:** username, name, email, password
- `POST /api/user/login`  
  **Parameters:** username, password
- `POST /api/user/logout`  
- `POST /api/user/getsession`  
  Gets current session username
- `POST /api/user/delete`  
- `POST /api/user/update`  
  **Parameters:** fields
  Fields is a JSON fields object, which can contain username, name and password.
- `POST /api/user/get`
  **Parameters:** username
- `POST /api/user/getall`
- `POST /api/user/getposts`
  **Parameters:** username
  
### Posts
- `POST /api/posts/get`  
  **Parameters:** key (the Firebase key of the post)
- `POST /api/posts/getall`  
- `POST /api/posts/create`  
  **Parameters:** title, content, optionally categories (which is a JSON array)
- `POST /api/posts/delete`  
  **Parameters:** key (the Firebase key of the post)
- `POST /api/posts/update`  
  **Parameters:** key (the Firebase key of the post) and fields (a JSON fields object, which can contain title and content)

### Categories
- `POST /api/categories/get`  
  **Parameters:** key (the Firebase key of the category)
- `POST /api/categories/getall`  
- `POST /api/categories/create`  
  **Parameters:** name  
  Response contains the category key
- `POST /api/categories/delete`  
  **Parameters:** key (the Firebase key of the category)
- `POST /api/categories/addpost`  
  **Parameters:** categoryKey, postKey
- `POST /api/categories/deletepost`  
  **Parameters:** categoryKey, postKey  