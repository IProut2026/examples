# Node.js Example

## Install

```bash
npm install axios
```

## Lookup IP

```javascript
const axios = require('axios');

async function lookup() {
    const response = await axios.get(
        'https://api.iprout.com/ip/8.8.8.8',
        {
            headers: {
                'X-API-Key': process.env.IPROUT_API_KEY
            }
        }
    );

    console.log(response.data);
}

lookup();
```

## Environment Variable

```bash
export IPROUT_API_KEY=your_api_key_here
```
