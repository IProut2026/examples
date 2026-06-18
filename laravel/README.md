# Laravel Example

## Environment Variable

```env
IPROUT_API_KEY=your_api_key_here
```

## Service Example

```php
use Illuminate\Support\Facades\Http;

$response = Http::withHeaders([
    'X-API-Key' => env('IPROUT_API_KEY'),
])->get('https://api.iprout.com/ip/8.8.8.8');

$data = $response->json();

dd($data);
```

## Controller Example

```php
public function lookup()
{
    $response = Http::withHeaders([
        'X-API-Key' => env('IPROUT_API_KEY'),
    ])->get('https://api.iprout.com/ip/8.8.8.8');

    return response()->json($response->json());
}
```
