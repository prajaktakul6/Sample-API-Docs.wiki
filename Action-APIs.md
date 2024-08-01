## Action APIs

## Create Reaction for Action

This API allows a user to add a new reaction to an action.

### Request

POST /actions/{action-id}/reactions

The following table lists the optional request attributes.

| Attribute | Type |  Description |
|-----------|------|--------------|
|`shortName` | String | The primary short name of the emoji to add—see [emoji](https://developer.atlassian.com/cloud/trello/rest/intro/#emoji). |
| `skinVariation` | String | The skin variation of the emoji to add—see [emoji](https://developer.atlassian.com/cloud/trello/rest/intro/#emoji). |
| `native` | String | The emoji to add as a native unicode emoji—see [emoji](https://developer.atlassian.com/cloud/trello/rest/intro/#emoji). |
| `unified` | String | The unified value of the emoji to add—see [emoji](https://developer.atlassian.com/cloud/trello/rest/intro/#emoji). |

### Examples

*Client Request*
```json
{
  "shortName": "<string>",
  "skinVariation": "<string>",
  "native": "<string>",
  "unified": "<string>"
}
```

*Server Response*

```json
200 OK
```