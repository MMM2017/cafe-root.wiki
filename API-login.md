## `POST login`
**Type**: *public*
**Description**: tries to authorize user with given username-password combination.

### Parameters

| Name       | Type                  | Description     |
|------------|-----------------------|-----------------|
| `username` | `string` **required** | Username        |
| `password` | `string` **required** | User's password |

### Success Answer

| Name       | Type      | Description                                     |
|------------|-----------|-------------------------------------------------|
| `success`  | `boolean` | Always `true`                                   |
| `role`     | `string`  | Role of the user, either `'cook'` or `'waiter'` |

### Errors

1. Incorrect username/password;
  - code: `auth_fail`
  - message: `Incorrect username/password pair.`
  - HTTP status: `401 Unauthorized`
