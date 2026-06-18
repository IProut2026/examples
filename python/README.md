# Python Example

## Install

```bash
pip install requests
```

## Lookup IP

```python
import os
import requests

response = requests.get(
    'https://api.iprout.com/ip/8.8.8.8',
    headers={
        'X-API-Key': os.getenv('IPROUT_API_KEY')
    }
)

print(response.json())
```

## Environment Variable

```bash
export IPROUT_API_KEY=your_api_key_here
```
