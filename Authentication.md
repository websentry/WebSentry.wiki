# User Authentication
## Request
<details>
<summary>
<b>Required Parameters</b>
</summary>
<br />

| Parameter | Optional | Type | Description |
|:-:|:-:|:-:|:-:|
| token | - | String | user token from log_in |  
</details>
<br />

> Example of calling [v1/user/info](User#info)
```
v1/user/info?token=eyJhbGciOiJ......6rY7GEfg-c
```

## Response
<details>
<summary>
<b>Possible Error Codes</b>
</summary>
<br />

| Error Code | Description |
|:-:|:-:|
| -1 | Authorisation error |

</details>
<br />

> Failure Example
``` JSON
{
    "code": -1,
    "msg": "Authorization error",
    "detail": "Failed to parse the token"
}
```

***


# Slave Authentication
## Request
<details>
<summary>
<b>Required Parameters</b>
</summary>
<br />

| Parameter | Optional | Type | Description |
|:-:|:-:|:-:|:-:|
| sid | - | String | a unique id of the slave |  
| key | - | String | slave key |  
</details>
<br />

> Example of calling v1/slave/init
```
v1/slave/init?sid=slave001&key=secretslavekey
```

## Response
<details>
<summary>
<b>Possible Error Codes</b>
</summary>
<br />

| Error Code | Description |
|:-:|:-:|
| -1 | Authorisation error |

</details>
<br />

> Failure Example
``` JSON
{
    "code": -1,
    "msg": "Authorization error",
}
```