
# Location

## Structure

`Location`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `geonameId` | `number \| undefined` | Optional | The geoname ID |
| `capital` | `string \| undefined` | Optional | The capital city |
| `languages` | [`Language[] \| undefined`](../../doc/models/language.md) | Optional | - |
| `countryFlag` | `string \| undefined` | Optional | URL to the country flag |
| `countryFlagEmoji` | `string \| undefined` | Optional | The country flag emoji |
| `countryFlagEmojiUnicode` | `string \| undefined` | Optional | The country flag emoji unicode |
| `callingCode` | `string \| undefined` | Optional | The calling code |
| `isEu` | `boolean \| undefined` | Optional | Whether the country is in the EU |

## Example (as JSON)

```json
{
  "geoname_id": 5368361,
  "capital": "Washington D.C.",
  "country_flag": "https://assets.ipstack.com/flags/us.svg",
  "country_flag_emoji": "🇺🇸",
  "country_flag_emoji_unicode": "U+1F1FA U+1F1F8",
  "calling_code": "1",
  "is_eu": false,
  "languages": [
    {
      "code": "code0",
      "name": "name2",
      "native": "native6"
    },
    {
      "code": "code0",
      "name": "name2",
      "native": "native6"
    },
    {
      "code": "code0",
      "name": "name2",
      "native": "native6"
    }
  ]
}
```

