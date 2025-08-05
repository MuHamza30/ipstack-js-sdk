
# IP Location

## Structure

`IPLocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ip` | `string \| undefined` | Optional | The IP address |
| `type` | `string \| undefined` | Optional | The type of IP address (ipv4 or ipv6) |
| `continentCode` | `string \| undefined` | Optional | The continent code |
| `continentName` | `string \| undefined` | Optional | The continent name |
| `countryCode` | `string \| undefined` | Optional | The country code |
| `countryName` | `string \| undefined` | Optional | The country name |
| `regionCode` | `string \| undefined` | Optional | The region code |
| `regionName` | `string \| undefined` | Optional | The region name |
| `city` | `string \| undefined` | Optional | The city name |
| `zip` | `string \| undefined` | Optional | The ZIP code |
| `latitude` | `number \| undefined` | Optional | The latitude |
| `longitude` | `number \| undefined` | Optional | The longitude |
| `location` | [`Location \| undefined`](../../doc/models/location.md) | Optional | - |
| `timeZone` | [`TimeZone \| undefined`](../../doc/models/time-zone.md) | Optional | - |
| `currency` | [`Currency \| undefined`](../../doc/models/currency.md) | Optional | - |
| `connection` | [`Connection \| undefined`](../../doc/models/connection.md) | Optional | - |
| `hostname` | `string \| undefined` | Optional | The hostname (when hostname=1 parameter is used) |

## Example (as JSON)

```json
{
  "ip": "134.201.250.155",
  "type": "ipv4",
  "continent_code": "NA",
  "continent_name": "North America",
  "country_code": "US",
  "country_name": "United States",
  "region_code": "CA",
  "region_name": "California",
  "city": "Los Angeles",
  "zip": "90012",
  "latitude": 34.0655517578125,
  "longitude": -118.240539550781,
  "hostname": "160.39.144.19"
}
```

