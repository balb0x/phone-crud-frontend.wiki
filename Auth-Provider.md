The auth provider found in this project is a modification of the base provider provided by react-admin. The following information has been extracted and modified according to the project from the react-admin Wiki.

React-admin lets you secure your admin app with the authentication strategy of your choice. Since there are many possible strategies (Basic Auth, JWT, OAuth, etc.), react-admin delegates authentication logic to an `authProvider`.

In this case, the backed is secured with JWT tokens so it has been modified according to the specifications

React-admin calls the authProvider methods with the following params:


| Method         | Usage                                                    | Parameters format                                                                        |
|----------------|----------------------------------------------------------|------------------------------------------------------------------------------------------|
| `login`          | Log a user in                                            | `{"username": "{username}", "password": "{password}"}`                                           |
| `checkError`     | Check if a dataProvider error is an authentication error |  |
| `checkAuth`      | Check credentials before moving to a new route           |  |
| `logout`         | Log a user out                                           |                                                                                          |
| `getIdentity`    | Get the current user identity                            |                                                                                          |
| `getPermissions` | Get the current user credentials                         |  |