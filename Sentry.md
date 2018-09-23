# Request full screenshot
> request a full page screenshot

| Method | Path | Auth |
|:-:|:-:|:-:|
| POST | v1/sentry/request_full_screenshot | [User](Authentication#user-authentication) |

## Request

<details>
<summary>
<b>Request Parameters</b>
</summary>
<br />

| Parameter | Optional | Type | Description |
|:-:|:-:|:-:|:-:|
| url | - | String | The url of the target page|

</details>
<br />

```
v1/sentry/request_full_screenshot?url=https://www.google.com/
```

## Response

<details>
<summary>
<b>Possible Error Codes</b>
</summary>
<br />

| Error Code | Description | Note |
|:-:|:-:|:-:|
| -2 | Wrong parameter | Wrong protocol (http\https only) |

</details>
<br />

> Success Example
``` JSON
{
    "code": 0,
    "msg": "OK",
    "data": {
        "taskId": 430822103
    }
}
```

***

# Wait full screenshot
> wait for the given full screenshot task to be finished  
> **this is a long polling request**

| Method | Path | Auth |
|:-:|:-:|:-:|
| POST | v1/sentry/wait_full_screenshot | [User](Authentication#user-authentication) |

## Request

<details>
<summary>
<b>Request Parameters</b>
</summary>
<br />

| Parameter | Optional | Type | Description |
|:-:|:-:|:-:|:-:|
| taskId | - | Integer | Task ID |

</details>
<br />

```
v1/sentry/wait_full_screenshot?taskId=430822103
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
| -5 | Record does not exist | - |

</details>
<br />

> Success Example  
> *the task is successfully completed only if the feedbackCode == 1*
``` JSON
{
    "code": 0,
    "msg": "OK",
    "data": {
        "complete": true,
	"feedbackCode": 0,
	"feedbackMsg": "OK",
    }
}
```

> Timeout Example
``` JSON
{
    "code": 0,
    "msg": "OK",
    "data": {
        "complete": false
    }
}
```

***

# Get full screenshot
> get the full screenshot image

| Method | Path | Auth |
|:-:|:-:|:-:|
| GET | v1/sentry/get_full_screenshot | [User](Authentication#user-authentication) |

## Request

<details>
<summary>
<b>Request Parameters</b>
</summary>
<br />

| Parameter | Optional | Type | Description |
|:-:|:-:|:-:|:-:|
| taskId | - | Integer | Task ID |

</details>
<br />

```
v1/sentry/get_full_screenshot?taskId=430822103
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

</details>
<br />

***

# Create
> create a new sentry

| Method | Path | Auth |
|:-:|:-:|:-:|
| POST | v1/sentry/create | [User](Authentication#user-authentication) |

## Request

<details>
<summary>
<b>Request Parameters</b>
</summary>
<br />

| Parameter | Optional | Type | Description |
|:-:|:-:|:-:|:-:|
| name | - | String | Name |
| url | - | String | The url of the target page |
| x | - | Integer | X coordinate |
| y | - | Integer | Y coordinate |
| width | - | Integer | Area width |
| height | - | Integer | Area height |
| notification | - | String | Id of the notification method |

</details>
<br />

```
v1/sentry/create?name=Google Doodle&url=https://www.google.com/&x=233&y=164&width=249&height=87&notification=5b5ad175d1cbcc1dc262a74f
```

## Response

<details>
<summary>
<b>Possible Error Codes</b>
</summary>
<br />

| Error Code | Description | Note |
|:-:|:-:|:-:|
| -2 | Wrong parameter | Wrong protocol (http\https only) |
| -2 | Wrong parameter | - |
| -5 | Record does not exist | notification does not exist |
| -1001 | Area too large | - |

</details>
<br />

> Success Example
``` JSON
{
    "code": 0,
    "msg": "OK",
    "data": {
        "sentryId": "5b6f03fbd91333ad6108d2e1"
    }
}
```

***

# List
> list all the sentries

| Method | Path | Auth |
|:-:|:-:|:-:|
| POST | v1/sentry/list | [User](Authentication#user-authentication) |

## Request

<details>
<summary>
<b>Request Parameters</b>
</summary>
<br />

| Parameter | Optional | Type | Description |
|:-:|:-:|:-:|:-:|
| - | - | - | - |

</details>
<br />

```
v1/sentry/list?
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
        "sentries": [
            {
                "id": "5b66def126b12d6486892931",
                "name": "Example Site",
                "url": "https://www.example.com/",
                "lastCheckTime": "2018-07-28T22:05:22.69+10:00"
            },
            {
                "id": "5b6f03fbd91333ad6108d2e1",
                "name": "Google Doodle",
                "url": "https://www.google.com/",
                "lastCheckTime": "2018-09-13T23:04:02.258+10:00"
            }
        ]
    }
}
```

***