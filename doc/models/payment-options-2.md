
# Payment Options 2

## Structure

`PaymentOptions2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AcceptsCreditCards` | `boolean` | Required | - | boolean getAcceptsCreditCards() | setAcceptsCreditCards(boolean acceptsCreditCards) |
| `AcceptsDebitCards` | `Boolean` | Optional | - | Boolean getAcceptsDebitCards() | setAcceptsDebitCards(Boolean acceptsDebitCards) |
| `AcceptsCashOnly` | `Boolean` | Optional | - | Boolean getAcceptsCashOnly() | setAcceptsCashOnly(Boolean acceptsCashOnly) |
| `AcceptsNfc` | `Boolean` | Optional | - | Boolean getAcceptsNfc() | setAcceptsNfc(Boolean acceptsNfc) |

## Example (as JSON)

```json
{
  "acceptsCreditCards": true,
  "acceptsDebitCards": true,
  "acceptsCashOnly": false,
  "acceptsNfc": true
}
```

