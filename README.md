
# Wild Horizons – Travel Destinations REST API

A lightweight REST API built using native Node.js that provides access to a collection of fascinating and unusual destinations around the world.

The project explores fundamental backend development concepts, including HTTP servers, API routing, path parameters, query parameters, data filtering and structured JSON responses, without relying on external frameworks.

## Features

- Native Node.js HTTP server
- Dataset of 19 unique global destinations
- Filter destinations by continent and country
- Filter destinations based on public accessibility
- Support for multiple query parameters
- Case-insensitive location filtering
- Structured JSON responses
- Modular backend architecture
- Cross-Origin Resource Sharing (CORS) support
- HTTP status codes and basic route error handling
- Zero external dependencies

## Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | Backend runtime environment |
| JavaScript (ES6+) | Application logic |
| Native HTTP Module | Server creation and routing |
| REST API | API architecture |
| JSON | Data representation |
| npm | Project configuration and execution |

## Project Structure

```text
wild-horizons-api/
├── data/
│   └── data.js
├── database/
│   └── db.js
├── utils/
│   ├── getDataByPathParams.js
│   ├── getDataByQueryParams.js
│   └── sendJSONResponse.js
├── server.js
├── package.json
├── package-lock.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js
- npm
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/Arpit-AD2609/wild-horizons-api.git
```

Navigate to the project directory:

```bash
cd wild-horizons-api
```

Start the server:

```bash
npm start
```

The server will be available at:

```text
http://localhost:8000
```

No external package installation is required.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api` | Retrieve all destinations |
| GET | `/api/continent/Asia` | Retrieve destinations in Asia |
| GET | `/api/country/Japan` | Retrieve destinations in Japan |
| GET | `/api?continent=Europe` | Filter by continent |
| GET | `/api?country=Japan` | Filter by country |
| GET | `/api?is_open_to_public=true` | Retrieve publicly accessible destinations |
| GET | `/api?continent=Asia&is_open_to_public=true` | Apply multiple filters |

## Example API Request

```bash
curl "http://localhost:8000/api?country=Japan"
```

The API returns a JSON array of destinations matching the specified filters.

## Data Structure

Each destination contains the following fields:

- `name` – Name of the destination
- `location` – Geographical location
- `country` – Country
- `continent` – Continent
- `is_open_to_public` – Public accessibility status
- `details` – Description and interesting facts
- `uuid` – Unique destination identifier

## How It Works

1. The client sends an HTTP GET request to the server.
2. The server retrieves destination data from a local JavaScript dataset.
3. The requested URL and query parameters are extracted.
4. Utility functions filter the dataset according to the request.
5. The server returns the filtered data as a JSON response.
6. Unsupported routes return a 404 error response.

## Learning Objectives

This project serves as a practical exploration of core backend engineering concepts:

- Building HTTP servers from scratch
- Understanding REST API fundamentals
- Handling HTTP requests and responses
- Working with URL and query parameters
- Implementing reusable utility functions
- Filtering structured datasets
- Organizing modular backend applications
- Understanding server-side JavaScript

## Future Improvements

- Integration with PostgreSQL or MongoDB
- Migration to Express.js
- Input validation and improved error handling
- Pagination and sorting
- Automated API testing
- Swagger/OpenAPI documentation
- Frontend interface for exploring destinations
- Cloud deployment

## Acknowledgements

Based on the Wild Horizons educational project by Tom Chant.

## License

ISC, as specified in the original project configuration.
