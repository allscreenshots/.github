# AllScreenshots

**High-quality website screenshots via API** - Capture, compose, and schedule screenshots at scale.

## Official SDKs

We provide official SDKs for all major programming languages:

| Language | Package | Documentation |
|----------|---------|---------------|
| **TypeScript/JavaScript** | [`allscreenshots-sdk-typescript`](https://github.com/allscreenshots/allscreenshots-sdk-typescript) | [README](https://github.com/allscreenshots/allscreenshots-sdk-typescript#readme) |
| **Python** | [`allscreenshots-sdk-python`](https://github.com/allscreenshots/allscreenshots-sdk-python) | [README](https://github.com/allscreenshots/allscreenshots-sdk-python#readme) |
| **Go** | [`allscreenshots-sdk-go`](https://github.com/allscreenshots/allscreenshots-sdk-go) | [README](https://github.com/allscreenshots/allscreenshots-sdk-go#readme) |
| **Java** | [`allscreenshots-sdk-java`](https://github.com/allscreenshots/allscreenshots-sdk-java) | [README](https://github.com/allscreenshots/allscreenshots-sdk-java#readme) |
| **PHP** | [`allscreenshots-sdk-php`](https://github.com/allscreenshots/allscreenshots-sdk-php) | [README](https://github.com/allscreenshots/allscreenshots-sdk-php#readme) |
| **.NET** | [`allscreenshots-sdk-dotnet`](https://github.com/allscreenshots/allscreenshots-sdk-dotnet) | [README](https://github.com/allscreenshots/allscreenshots-sdk-dotnet#readme) |
| **Rust** | [`allscreenshots-sdk-rust`](https://github.com/allscreenshots/allscreenshots-sdk-rust) | [README](https://github.com/allscreenshots/allscreenshots-sdk-rust#readme) |
| **Swift** | [`allscreenshots-sdk-swift`](https://github.com/allscreenshots/allscreenshots-sdk-swift) | [README](https://github.com/allscreenshots/allscreenshots-sdk-swift#readme) |

## Features

- **Screenshot capture** - Take high-quality screenshots of any website
- **Bulk processing** - Capture multiple URLs in a single request
- **Image composition** - Combine multiple screenshots into collages and grids
- **Scheduled captures** - Automate recurring screenshot tasks
- **Usage tracking** - Monitor your API usage and quotas

## Quick start

```typescript
// TypeScript example
import { AllScreenshotsClient } from '@allscreenshots/sdk';

const client = new AllScreenshotsClient({ apiKey: 'your-api-key' });

const screenshot = await client.screenshots.capture({
  url: 'https://example.com',
  format: 'png',
  viewport: { width: 1920, height: 1080 }
});
```

## Links

- [Website](https://allscreenshots.com)
- [API Documentation](https://allscreenshots.com/docs)
- [Support](https://allscreenshots.com/support)
