# Umami Status Public API

[中文版 README](README.md) | **English README**

A Umami website analytics data public API service based on Cloudflare Worker, providing RESTful API interfaces for website visit statistics. Supports private deployment.

## Features

- 🚀 Based on Cloudflare Worker technology for fast response
- 📊 Provides visit statistics for today, yesterday, last 30 days, and last year
- 💾 Built-in caching mechanism to reduce pressure on Umami server (default 10 minutes)
- 🔒 Supports CORS cross-origin access
- 🐳 Supports Docker deployment
- ⚡ Uses workerd runtime, supports Docker self-hosted deployment with excellent performance

## API Interface

### Get Statistics Data

**Request Method:** `GET /`

**Response Format:**
```json
{
  "today_uv": 123,        // Today's unique visitors
  "today_pv": 456,        // Today's page views
  "yesterday_uv": 98,     // Yesterday's unique visitors
  "yesterday_pv": 234,    // Yesterday's page views
  "last_month_pv": 12345, // Last 30 days page views
  "last_year_pv": 123456  // Last year page views
}
```

## Quick Start

### Deploy with CloudFlare Workers

1. Log in to the Cloudflare console and create a new Worker project.
2. Copy the content of [`worker/status.js`](worker/status.js) file to the `index.js` file in your Worker project.
3. Modify the `CONFIG` object in the `index.js` file to configure Umami information:
   - `API_BASE_URL`: Base URL of your Umami server
   - `USERNAME`: Umami login username
   - `PASSWORD`: Umami login password
   - `WEBSITE_ID`: Website ID to track (available in Umami dashboard)
   - `CACHE_TIME`: Data cache time in seconds (default 600 seconds)
4. Deploy the Worker project.
5. Configure domain:
   - Configure a custom domain for the Worker project in Cloudflare console (e.g., `api.umami-status.domain.com`)
   - Add DNS record to point the domain to the Worker project domain

### Deploy with Docker

1. Clone the project
```bash
git clone https://github.com/iWangJiaxiang/umami-status-public-api
cd umami-status-public-api
```

2. Configure parameters
Edit the `CONFIG` object in `worker/status.js` file:
```javascript
const CONFIG = {
  API_BASE_URL: 'https://your-umami-domain.com',  // Your Umami server address
  USERNAME: 'your-username',                       // Umami username
  PASSWORD: 'your-password',                       // Umami password
  WEBSITE_ID: 'your-website-id',                   // Website ID
  CACHE_TIME: 600                                  // Cache time (seconds)
}
```

3. Start the service
```bash
docker-compose up -d
```

4. Access the API
The service will start at `http://localhost:8080`, you can test it with:
```bash
curl http://localhost:8080
```

5. Configure public access

Use reverse proxy to map the service port to a public port.

Enjoy!

### Local Development

If you want to run in a local development environment:

1. Install workerd
```bash
npm install -g @cloudflare/workerd
```

2. Run the service
```bash
workerd serve worker/worker.capnp
```

## Configuration

### `CONFIG` object in `worker/status.js` file

- `API_BASE_URL`: Base URL of your Umami server
- `USERNAME`: Umami login username
- `PASSWORD`: Umami login password
- `WEBSITE_ID`: Website ID to track (available in Umami dashboard)
- `CACHE_TIME`: Data cache time in seconds (default 600 seconds)

### Caching Mechanism

- API has built-in 10-minute caching mechanism
- Cache includes authentication token and statistics data
- Effectively reduces request frequency to Umami server

## Project Structure

```
umami-status-public-api/
├── docker-compose.yml          # Docker compose file
└── worker/
    ├── status.js              # Main Worker script
    └── worker.capnp           # workerd configuration file
```

## Tech Stack

- **Runtime**: Cloudflare workerd
- **Language**: JavaScript (ES6+)
- **Containerization**: Docker
- **API**: RESTful API

## Notes

1. **Security**: Please ensure the security of Umami username and password, recommend using dedicated API user
2. **Access Frequency**: Built-in caching mechanism can reduce pressure on Umami server
3. **CORS**: Configured to allow cross-origin access, suitable for direct frontend calls
4. **Error Handling**: API includes complete error handling mechanism

## License

This project is released under an open source license. Please check the LICENSE file for specific license information.

## Contributing

Welcome to submit Issues and Pull Requests to improve this project!

## Acknowledgments

For the birth of this project, please refer to the blog articles: [(Chinese) Deploy Umami Display API to Provide PV Data for Blog](https://blog.jiaxiang.wang/articles/umami-status-public-api) and [[(Chinese) Umami: Self-hosted Website Visit Statistics Service to Break Through Browser Ad Blocking](https://blog.jiaxiang.wang/articles/self-host-umami-to-break-through-ad-blockers/)

JS script ported from PHP version, original reference: [[(Chinese) Use Docker to Build Umami Statistics, Display API for PV and UV Data of Nearly One Year](https://blog.zhheo.com/p/61e9.html)

Private deployment version workerd runtime: https://github.com/JacobLinCool/workerd-docker

## References

- Cloudflare Workers Documentation
- Umami Analytics Documentation