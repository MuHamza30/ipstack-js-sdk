
# Time Zone

## Structure

`TimeZone`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | The timezone ID |
| `currentTime` | `string \| undefined` | Optional | The current time in the timezone |
| `gmtOffset` | `number \| undefined` | Optional | The GMT offset in seconds |
| `code` | `string \| undefined` | Optional | The timezone code |
| `isDaylightSaving` | `boolean \| undefined` | Optional | Whether daylight saving is active |

## Example (as JSON)

```json
{
  "id": "America/Los_Angeles",
  "current_time": "02/15/2024 13:07:34",
  "gmt_offset": -28800,
  "code": "PST",
  "is_daylight_saving": false
}
```

