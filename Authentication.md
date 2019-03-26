# User Authentication
## Request
<details>
<summary>
<b>Required Parameters</b>
</summary>
<br />

| Parameter | Type | Optional | Data Type | Description |
|:-:|:-:|:-:|:-:|:-:|
| WS-User-Token | Header | - | String | user token from log_in |  
</details>
<br />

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

| Parameter | Type | Optional | Data Type | Description |
|:-:|:-:|:-:|:-:|:-:|
| sid | Query String | - | String | a unique id of the slave |  
| WS-Slave-Key | Header | - | String | slave key |  
</details>
<br />

> Example of calling v1/slave/init
```
v1/slave/init?sid=slave001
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