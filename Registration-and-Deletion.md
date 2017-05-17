Registration and Deletion of an Entity is obtained by sending a request to

`{{yourlogicalserver.online}}/{{entity}}/register` or `{{yourlogicalserver.online}}/{{entity}}/delete`

for reference check out Models package in the source.

Example of request

URL : `{{yoursite.online}}/developer/register` or `{{yoursite.online}}/developer/login`
```
Email : custom@email.org
Password  : secret_password
```
Example of response:
```
SessionToken : SHA512 Session Token connected to the session
```
If some error occurred an ErrorMessage response is sent.

NOTE: Register and login take exactly same params in this implementation.