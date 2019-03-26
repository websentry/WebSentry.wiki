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

| Parameter | Type | Optional | Data Type | Description |
|:-:|:-:|:-:|:-:|:-:|
| - | - | - | - | - |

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

| Error Code | Description | Note |
|:-:|:-:|:-:|
| - | - | - |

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

***

# Get verification
> generate verification code and sent to the user by email 

| Method | Path | Auth |
|:-:|:-:|:-:|
| POST | v1/get_verification | - |

## Request

<details>
<summary>
<b>Request Parameters</b>
</summary>
<br />

| Parameter | Type | Optional | Data Type | Description |
|:-:|:-:|:-:|:-:|:-:|
| email | Query String | - | String | Email address |

</details>
<br />

```
v1/get_verification?email=test@example.com
```

## Response

<details>
<summary>
<b>Possible Error Codes</b>
</summary>
<br />

| Error Code | Description | Note |
|:-:|:-:|:-:|
| -2 | Wrong parameter | - |
| -6 | Record already exists | - |

</details>
<br />


> Success Example
``` JSON
{
    "code": 0,
    "msg": "OK",
}
```

***

# Create user
> register a new user

| Method | Path | Auth |
|:-:|:-:|:-:|
| POST | v1/create_user | - |

## Request

<details>
<summary>
<b>Request Parameters</b>
</summary>
<br />

| Parameter | Type | Optional | Data Type | Description |
|:-:|:-:|:-:|:-:|:-:|
| email | Query String | - | String | Email address |
| verification | Query String | - | String | Verification code |
| password | Post Form | - | String | Password |

</details>
<br />

```
v1/create_user?email=test@test.com&password=123&verification=737475
```

## Response

<details>
<summary>
<b>Possible Error Codes</b>
</summary>
<br />

| Error Code | Description | Note |
|:-:|:-:|:-:|
| -1 | Authorisation error | Wrong verification code |
| -2 | Wrong parameter | - |
| -6 | Record already exists | - |

</details>
<br />


> Success Example
``` JSON
{
    "code": 0,
    "msg": "OK",
}
```

***

# Login

| Method | Path | Auth |
|:-:|:-:|:-:|
| POST | v1/login | - |

## Request

<details>
<summary>
<b>Request Parameters</b>
</summary>
<br />

| Parameter | Type | Optional | Data Type | Description |
|:-:|:-:|:-:|:-:|:-:|
| email | Query String | - | String | Email address |
| password | Post Form | - | String | Password |

</details>
<br />

```
v1/login?email=test@example.com&password=123
```

## Response

<details>
<summary>
<b>Possible Error Codes</b>
</summary>
<br />

| Error Code | Description | Note |
|:-:|:-:|:-:|
| -1 | Authorisation error | - |
| -2 | Wrong parameter | - |
| -4 | Exceeded limits | - |
| -5 | Record does not exist | - |


</details>
<br />


> Success Example
``` JSON
{
    "code": 0,
    "msg": "OK",
    "data": {
        "token": "eyJhbGciOiJ......6rY7GEfg-c"
    }
}
```
