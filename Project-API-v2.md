## List of API by type
* [Authentication](#Authentication)
* [Private View](#Private-View)
* [Public View](#Public-View)

## Authentication
API for authentication features like login, logout, register
<details>
  <summary>Login: <code>/api/v2/login</code></summary>
  <p>Login through API service using POST request</p>
  <table>
    <tr><th>POST request data</th><th>description</th></tr>
    <tr><th>username</th><th>string of username</th></tr>
    <tr><th>password</th><th>string of password</th></tr>
  </table>
</details>
<details>
  <summary>Logout: <code>/api/v2/logout</code></summary>
  <p>When you use this, it will log you out from API service immediately</p>
</details>
<details>
  <summary>Register: <code>/api/v2/register</code></summary>
  <p>Register through API service using POST request</p>
  <table>
    <tr><th>POST request data</th><th>description</th></tr>
    <tr><th>username</th><th>string of username</th></tr>
    <tr><th>email</th><th>string with email format</th></tr>
    <tr><th>password</th><th>string of password</th></tr>
  </table>
</details>
<details>
  <summary>Get token: <code>/api/v2/get-auth-token</code></summary>
  <p>Get authentication token through API service using POST request</p>
  <table>
    <tr><th>POST request data</th><th>description</th></tr>
    <tr><th>username</th><th>string of username</th></tr>
    <tr><th>password</th><th>string of password</th></tr>
  </table>
  <p>You'll receive your token in form of JSON</p>
  <code> {"token": "your-generated-token-here"} </code>
</details>

## Private View
API for load private data that required login
<details>
  <summary>User Detail: <code>/api/v2/me</code></summary>
  <p>Get user detail</p>
  <table>
    <tr><th>GET response data</th><th>description</th></tr>
    <tr><th>user</th><th>dict of user detail</th></tr>
    <tr><th>calendar</th><th>list of calendar detail that owned by user</th></tr>
    <tr><th>my_custom_tag</th><th>list of custom calendar tag that owned by user</th></tr>
    <tr><th>available_tag</th><th>list of tag that can be use</th></tr>
  </table>
</details>
<details>
  <summary>Follow status of user: <code>/api/v2/me/follow</code></summary>
  <p>Get follow status detail and follow or unfollow another user</p>
  <p>Get response data: list of followed user detail</p>
  <table>
    <tr><th>GET response data</th><th>description</th></tr>
    <tr><th>-</th><th>list of follow status</th></tr>
  </table>
  <table>
    <tr><th>POST request data</th><th>description</th></tr>
    <tr><th>option</th><th>follow or unfollow</th></tr>
    <tr><th>follow_id</th><th>user id of a person that you want to follow or unfollow</th></tr>
  </table>
</details>
<details>
  <summary>Create custom tag: <code>/api/v2/me/add_new_tag</code></summary>
  <p>Add new custom tag</p>
  <table>
    <tr><th>POST request data</th><th>description</th></tr>
    <tr><th>tag</th><th>custom tag name</th></tr>
  </table>
</details>
<details>
  <summary>User calendar detail: <code>/api/v2/me/[calendar_slug]</code></summary>
  <p>Add new custom tag</p>
  <table>
    <tr><th>GET response data</th><th>description</th></tr>
    <tr><th>user</th><th>dict of user detail</th></tr>
    <tr><th>calendar</th><th>dict of calendar detail that owned by user</th></tr>
    <tr><th>event</th><th>dict of event detail classify by tag name</th></tr>
    <tr><th>tag</th><th>list of tag name that can be use in this calendar</th></tr>
  </table>
</details>

## Public View
API for public information like search and public calendar data
<details>
  <summary>Calendar list: <code>/api/v2/calendar</code></summary>
  <p>Get list of all calendar</p>
  <table>
    <tr><th>GET response data</th><th>description</th></tr>
    <tr><th>-</th><th>list of calendar detail</th></tr>
  </table>
</details>
<details>
  <summary>Calendar detail: <code>/api/v2/calendar/[calendar_slug]</code></summary>
  <p>Get calendar detail with out private event of that calendar</p>
  <table>
    <tr><th>GET response data</th><th>description</th></tr>
    <tr><th>user</th><th>dict of user detail</th></tr>
    <tr><th>calendar</th><th>dict of calendar detail that owned by user</th></tr>
    <tr><th>event</th><th>dict of event detail classify by tag name</th></tr>
    <tr><th>tag</th><th>list of tag name that can be use in this calendar</th></tr>
  </table>
</details>
<details>
  <summary>Event detail: <code>/api/v2/calendar/[calendar_slug]/[event_slug]</code></summary>
  <p>Get calendar detail with out private event of that calendar</p>
  <table>
    <tr><th>GET response data</th><th>description</th></tr>
    <tr><th>-</th><th>dict of event detail</th></tr>
  </table>
</details>
<details>
  <summary>Search: <code>/api/v2/search</summary>
  <p>Get calendar, event, and tag detail</p>
  <table>
    <tr><th>GET response data</th><th>description</th></tr>
    <tr><th>calendar</th><th>list of calendar detail</th></tr>
    <tr><th>event</th><th>list of event detail</th></tr>
    <tr><th>tag</th><th>list of tag detail</th></tr>
  </table>
</details>
<details>
  <summary>User list: <code>/api/v2/users</code></summary>
  <p>Get user list</p>
  <table>
    <tr><th>GET response data</th><th>description</th></tr>
    <tr><th>-</th><th>list of user detail</th></tr>
  </table>
</details>
<details>
  <summary>User list: <code>/api/v2/fs</code></summary>
  <p>Get follow status list</p>
  <table>
    <tr><th>GET response data</th><th>description</th></tr>
    <tr><th>-</th><th>list of follow status detail</th></tr>
  </table>
</details>
