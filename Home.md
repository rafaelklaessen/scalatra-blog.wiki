# scalatra-blog wiki

Scalatra-blog is a very basic blog system written in Scalatra. All communications to it go via AJAX.
For example, to create a post you do (with jQuery from the homepage): `$.post('/api/posts/create', { title: "Title", content: "content" }, (data) => { console.log(data); });`

This wiki is made to list all routes and functions.

---

## Routes

### User

- `POST /api/user/register`
  **Parameters: username, name, email, password**
- `POST /api/user/login`
  **Parameters: username, password**
- `POST /api/user/logout`
- `POST /api/user/getsession`
  Gets current session username
- `POST /api/user/delete`
- `POST /api/user/update`
  **Parameters: fields**
  Fields is a JSON fields object, which can contain username, name and password.
  
  

### Posts

### Categories