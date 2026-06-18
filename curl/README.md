# cURL Examples

## Lookup Specific IP

```bash
curl -H "X-API-Key: YOUR_API_KEY" \
https://api.iprout.com/ip/8.8.8.8
```

## Using Bearer Authentication

```bash
curl -H "Authorization: Bearer YOUR_API_KEY" \
https://api.iprout.com/ip/8.8.8.8
```

## Lookup Your Current IP

```bash
curl -H "X-API-Key: YOUR_API_KEY" \
https://api.iprout.com/ip
```
