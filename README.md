# URL Shortener Microservice

A URL shortener microservice API built with Node.js and Express for the freeCodeCamp Backend Development certification.

## Features

- Create short URLs from long URLs
- Redirect to original URLs using short codes
- URL validation with DNS lookup
- Error handling for invalid URLs
- Duplicate URL detection
- RESTful API endpoints

## Installation

```bash
npm install
```

## Usage

Start the server:
```bash
npm start
```

For development with auto-restart:
```bash
npm run dev
```

The server will run on `http://localhost:3000`

## API Endpoints

### POST /api/shorturl

Create a short URL from a long URL.

**Request Body:**
```json
{
  "url": "https://www.example.com"
}
```

**Success Response:**
```json
{
  "original_url": "https://www.example.com",
  "short_url": 1
}
```

**Error Response (Invalid URL):**
```json
{
  "error": "invalid url"
}
```

### GET /api/shorturl/:short_url

Redirect to the original URL using the short URL code.

**Example:**
```
GET /api/shorturl/1
```

**Response:**
Redirects to the original URL (e.g., `https://www.example.com`)

## URL Validation

The service validates URLs using the following criteria:

1. **Format Validation**: The URL must be properly formatted and parseable
2. **Protocol Validation**: Only `http://` and `https://` protocols are accepted
3. **DNS Validation**: The hostname must resolve to a valid IP address using DNS lookup

Invalid URLs will return `{ error: 'invalid url' }`

## Examples

### Using cURL:

**Create a short URL:**
```bash
curl -X POST -H "Content-Type: application/x-www-form-urlencoded" -d "url=https://www.freecodecamp.org" http://localhost:3000/api/shorturl
```

**Use the short URL:**
```bash
curl -L http://localhost:3000/api/shorturl/1
```

### Using the Web Interface:

1. Visit `http://localhost:3000`
2. Enter a valid URL in the form
3. Click "Shorten URL"
4. You'll receive a JSON response with the short URL
5. Visit `/api/shorturl/[short_url]` to be redirected

## How It Works

1. **URL Submission**: User submits a URL via POST request
2. **Validation**: The service validates the URL format and protocol
3. **DNS Lookup**: Verifies the hostname exists using `dns.lookup()`
4. **Storage**: If valid, stores the URL with a numeric short code
5. **Response**: Returns the original URL and short code
6. **Redirect**: When accessing the short URL, redirects to the original

## Data Storage

URLs are stored in-memory using a JavaScript object. Note that:
- Data persists only while the server is running
- Restarting the server will clear all stored URLs
- For production use, consider using a database (MongoDB, PostgreSQL, etc.)

## Project Structure

```
.
├── index.js           # Main server file with API logic
├── views/
│   └── index.html     # Web interface with form
├── package.json       # Project dependencies
├── vercel.json        # Vercel deployment configuration
└── README.md          # This file
```

## Technologies Used

- Node.js
- Express.js
- body-parser (for parsing POST request bodies)
- dns (Node.js core module for DNS lookups)
- CORS middleware

## Testing

Test the API endpoints using:
- Web browser: Visit `http://localhost:3000` and use the form
- cURL: Use the examples above
- API testing tools (Postman, Insomnia, etc.)

## Deployment

This project is configured for deployment on Vercel. Simply connect your GitHub repository to Vercel for automatic deployments.

## License

MIT
