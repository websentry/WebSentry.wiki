# Notification list
> get the list of notification

| Method | Path | Auth |
|:-:|:-:|:-:|
| POST | v1/notification/list | [User](Authentication#user-authentication) |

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
v1/notification/list?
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
        "notifications": [
            {
                "_id": "5b5ad175d1cbcc1dc262a74f",
                "name": "--default--",
                "type": "email",
                "setting": {
                    "email": "test@example.com"
                }
            },
            {
                "_id": "5b5c4e72d913333fca0e18b9",
                "name": "method1",
                "type": "serverchan",
                "setting": {
                    "sckey": "SCU10...be"
                }
            }
        ]
    }
}
```

***

# Add notification method (Serverchan)
> Server chan site: [http://sc.ftqq.com/3.version](http://sc.ftqq.com/3.version)

| Method | Path | Auth |
|:-:|:-:|:-:|
| POST | v1/notification/add_serverchan | [User](Authentication#user-authentication) |

## Request

<details>
<summary>
<b>Request Parameters</b>
</summary>
<br />

| Parameter | Type | Optional | Data Type | Description |
|:-:|:-:|:-:|:-:|:-:|
| name | Query String | - | String | Name |
| sckey | Query String | - | String | Server chan key |

</details>
<br />

```
v1/notification/add_serverchan?name=method1&sckey=SCU10...be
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
        "notificationId": "5b5c4e72d913333fca0e18b9"
    }
}
```