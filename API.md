# SmartCafe API

Our application modules (clients and server) are communicating in local network using REST API, exposed by the server. Server should have the same local IP address to make communicating easier. Clients should use this IP by default, but let user to change it, somewhere like in 'Preferences' screen.

### API request types

API requiests can be either *public* or *protected*. *Public* requests are available for everyone, and do not need any permissions. *Protected* requests (the majority of requests, indeed, are *protected*) can be performed only by authorized users. These users can be either waiters or cooks.

To perform a *protected* request, you should provide your request with cookies in headers, that you have received after authorization. *Public* ones do not have such requirements.

## API Specification

All queries should go to addresses like `<local_server_ip>:<port>/api/<request_path>`, where `<local_server_ip>` and `<port>` are constants (therefore changeable via 'Preferences'), and available `<request_path>` values are listed below, with description of action they do, parameters (if any) they had and response structure, all depending on http methods are used.

### Login/Logout Actions

- [login](https://github.com/MMM2017/cafe-root/wiki/API-login)
- [logout](https://github.com/MMM2017/cafe-root/wiki/API-logout)

### Menu Actions

- [menu](https://github.com/MMM2017/cafe-root/wiki/API-menu)
- [menu/&lt;id&gt;](https://github.com/MMM2017/cafe-root/wiki/API-menu-id)

### Ordering Actions

- [order](https://github.com/MMM2017/cafe-root/wiki/API-order)
- [order/&lt;id&gt;](https://github.com/MMM2017/cafe-root/wiki/API-order-id)

**TODO**

## Errors

Every error answer should be provided with this data:

| Name      | Type      | Description                                          |
|-----------|-----------|------------------------------------------------------|
| `error`   | `boolean` | Is always `true`                                     |
| `code`    | `string`  | Machine-readable error description                   |
| `message` | `string`  | Human-readable error description to be shown to user |

The common errors that may occur during communication are listed below.

### Client Errors

1. Someone tries to perform *protected* request without providing valid cookies;
  - code: `protected_request`
  - message: `You are not authorized to perform this action.`
  - HTTP status: `401 Unauthorized`
2. An authorized user tries to perform a request that is not allowed for his role;
  - code: `wrong_role`
  - message: `Waiters cannot perform this action.` or `Cooks can perform this action.`, depending on user's role
  - HTTP status: `403 Forbidden`
3. An authorized user tries to perform an API call that does not exist;
  - code: `no_method`
  - message: `The action you are trying to perform does not exist.`
  - HTTP status: `404 Not Found`
4. An object queried with API call does not exist (**WARNING**: discriminate from cases when empty list is returned);
  - code: `not_found`
  - message: `The object you are looking for does not exist.`
  - HTTP status: `404 Not Found`

### Server Errors

**TODO**
