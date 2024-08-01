## Create Reaction for Action

This API allows a user to add a new reaction to an action.

### Request

`POST /actions/{action-id}/reactions`

The following table lists the optional request attributes.

| Attribute       | Type   | Description                                                                                                             |
| --------------- | ------ | ----------------------------------------------------------------------------------------------------------------------- |
| `shortName`     | String | The primary short name of the emoji to add—see [emoji](https://developer.atlassian.com/cloud/trello/rest/intro/#emoji). |
| `skinVariation` | String | The skin variation of the emoji to add—see [emoji](https://developer.atlassian.com/cloud/trello/rest/intro/#emoji).     |
| `native`        | String | The emoji to add as a native unicode emoji—see [emoji](https://developer.atlassian.com/cloud/trello/rest/intro/#emoji). |
| `unified`       | String | The unified value of the emoji to add—see [emoji](https://developer.atlassian.com/cloud/trello/rest/intro/#emoji).      |

### Examples

*Client Request*
```json
{
  "shortName": "Smiling face",
  "skinVariation": "medium-light skin tone",
  "native": "U+1F642",
  "unified": "Slightly_Smiling_face"
}
```

*Server Response*

```json
200 OK
{
  "id": 12345
}
```

## Get the List for an Action

This API allows users to get a list for an Action.

### Request
`GET /actions/{action-id}/list`

### Response

The following table lists the default response attributes.

| Attribute    | Type    | Description                               |
| ------------ | ------- | ----------------------------------------- |
| `id`         | String  | The list ID.                              |
| `name`       | String  | The name of the list.                     |
| `closed`     | Boolean | Indicates whether the list is closed.     |
| `subscribed` | Boolean | Indicates whether the list is subscribed. |
| `limits`     | Object  | The limits for the list.                  |

### Examples

*Client Request*
```json
GET /actions/12345/list
```

*Server Response*
```json
{
    "id": "5abbe4b7ddc1b351ef961414",
    "name": "Things to buy today",
    "closed": true,
    "subscribed": true,
    "limits": {
        "attachments": {
            "perBoard": {
                "status": "ok",
                "disableAt": 36000,
                "warnAt": 32400
            }
        }
    }
}
```

## Update an Action

This API allows users to update a particular action. Only comment actions can be updated.

### Request

`PUT /actions/{id}`

The following table lists the required request attributes.

| Attribute | Type   | Description                   |
| --------- | ------ | ----------------------------- |
| `text`    | String | The new text for the comment. |

### Examples

*Client Request*

```json
PUT /actions/12345
{
  "text": "This comment is now updated with this action."
}  
```

*Server Response*

```json
200 OK
```

## Delete Action

This API allows users to delete an action.

### Request

`DEL /actions/{action-id}`

### Examples

*Client Request*
```json
DEL /actions/12345
```

*Server Response*
```json
200 OK
Success
```
