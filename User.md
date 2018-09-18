# Info
> retrieve basic info of the current user

| Method | Path | Auth |
|:-:|:-:|:-:|
| POST | v1/user/info | [User](Authentication#user-authentication) |

## Request

<details>
<summary>
<b>Request Parameters</b>
</summary>
<br />

| Parameter | Optional | Type | Description |
|:-:|:-:|:-:|:-:|

</details>
<br />

```
v1/user/info?
```

## Response

<details>
<summary>
<b>Possible Error Codes</b>
</summary>
<br />

| Error Code | Description |
|:-:|:-:|

</details>
<br />


> Success Example
``` JSON
{
    "code": 0,
    "msg": "OK",
    "data": {
        "email": "test@example.com"
    }
}
```
