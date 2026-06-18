# IPRout Examples

Official examples for the IPRout API.

IPRout is a developer-first GeoIP and ASN lookup API providing country, region, city, timezone, latitude/longitude, and ASN intelligence data.

## Documentation

- Website: https://iprout.com
- Documentation: https://iprout.com/docs
- OpenAPI: https://iprout.com/docs/openapi.json

## Examples

- [cURL](./curl)
- [Laravel](./laravel)
- [Node.js](./nodejs)
- [Python](./python)

## Authentication

IPRout supports both authentication methods:

### X-API-Key

```http
X-API-Key: YOUR_API_KEY
```

### Bearer Token

```http
Authorization: Bearer YOUR_API_KEY
```

## Example Response

```json
{
  "ip": "8.8.8.8",
  "country_code": "US",
  "country": "United States",
  "region": "California",
  "city": "Mountain View",
  "timezone": "America/Los_Angeles",
  "latitude": 37.4056,
  "longitude": -122.0775,
  "asn": 15169,
  "organization": "Google LLC"
}
```

## Support

support@iprout.com
