# RiseFund

RiseFund is a crowdfunding REST API built with Node.js and Express. It supports user registration and authentication, campaign creation and discovery, donations, campaign updates and comments, user profiles, media uploads, and administrative campaign review.

## Features

- JWT-based user authentication with access and refresh tokens
- Donor and campaign fundraiser user roles
- Campaign creation, approval, categorization, comments, and sharing
- Donation recording and campaign dashboard statistics
- Beneficiary and recent-donor information
- Cloudinary profile, image, and document uploads
- Protected admin endpoints for user and campaign management
- MongoDB-backed persistence
- Docker Compose setup for the API and database

## Tech Stack

- Node.js and Express 5
- MongoDB and Mongoose
- JWT, bcrypt, and HTTP cookies
- Cloudinary and Multer
- Helmet and CORS
- Docker and Docker Compose

## Project Structure

```text
RiseFund/
├── config/          # Cloudinary and Multer configuration
├── controllers/     # Request handlers and application logic
├── middleware/      # Authentication and authorization middleware
├── models/          # Mongoose data models
├── Routers/         # Express route definitions
├── utils/           # Shared utilities
├── assets/          # Static image assets
├── server.js        # Application entry point
├── db.js            # MongoDB connection
└── docker-compose.yml
```

## Prerequisites

- Node.js 18 or newer
- npm
- MongoDB, or Docker with Docker Compose
- A Cloudinary account for media uploads

## Environment Variables

Create a `.env` file in the project root:

```dotenv
PORT=3000
MONGO_URI=mongodb://localhost:27017/Crowdfunding

ACCESS_SECRET_KEY=replace-with-a-long-random-access-secret
REFRESH_SECRET_KEY=replace-with-a-long-random-refresh-secret

CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
```

`MONGO_URI` is required. The JWT and Cloudinary variables are required for the corresponding authentication and upload features.

When using Docker Compose, the same `.env` file supplies variables to the application container.

## Local Setup

```bash
npm install
npm start
```

The API will start on `http://localhost:3000` by default. Verify it with:

```bash
curl http://localhost:3000/
```

The root endpoint returns `Server is alive!`.

## Docker Setup

```bash
docker compose up --build
```

This starts:

- RiseFund API on port `3000`
- MongoDB on port `27017`
- A persistent Docker volume named `mongo-data`

For local Docker MongoDB, set `MONGO_URI=mongodb://mongo:27017/Crowdfunding` in `.env`. If MongoDB is running outside Docker, use an appropriate host address instead.

Stop the services with:

```bash
docker compose down
```

Add `-v` to remove the MongoDB data volume.

## API Overview

All application endpoints are mounted below `/api`.

| Area | Base path | Description |
| --- | --- | --- |
| Authentication | `/api/auth` | Registration, login, token refresh, and logout |
| Campaigns | `/api/campaigns` | Campaign discovery, details, comments, updates, and sharing |
| Users | `/api/users` | Profiles, fundraising history, donations, and dashboard data |
| Donations | `/api/donation/:campaignId` | Donation creation |
| Fundraisers | `/api/campaignform` | Authenticated campaign creation |
| Updates | `/api/updates` | Campaign update retrieval |
| Admin | `/api/admin` | Admin authentication and management endpoints |

### Authentication

- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/token`
- `DELETE /api/auth/logout`

Authentication is implemented with JWT access and refresh tokens. Protected routes require an authenticated user or a valid admin token.

### Campaigns

- `GET /api/campaigns`
- `GET /api/campaigns/category/:categoryName`
- `GET /api/campaigns/:id`
- `GET /api/campaigns/:id/campaigner`
- `GET /api/campaigns/:id/beneficiary`
- `GET /api/campaigns/recent-donors/:id`
- `GET /api/campaigns/:id/comments`
- `POST /api/campaigns/:id/comment`
- `POST /api/campaigns/:id/share`
- `POST /api/campaigns/:id/update`

### Donations and Fundraisers

- `POST /api/donation/:campaignId`
- `POST /api/campaignform`
- `GET /api/updates/:campaignId`

The campaign form accepts `images` and `files` multipart fields. Upload limits are five images and two documents per request.

### Admin

- `POST /api/admin/login`
- `POST /api/admin/register`
- `GET /api/admin/users`
- `GET /api/admin/campaigns`
- `GET /api/admin/mycampaigns`
- `PATCH /api/admin/campaign/:id/approve`
- `GET /api/admin/donations`

## CORS

The API allows credentialed requests from these local and deployed origins:

- `http://127.0.0.1:5500`
- `http://localhost:5500`
- `http://localhost:5173`
- `http://127.0.0.1:5501`
- `https://crowdfundingfrontend.onrender.com`

Update the CORS configuration in `server.js` when adding another frontend origin.

## Testing

No automated test suite or test script is currently configured.

## Deployment

Deploy the service with a Node.js-compatible host or the included Docker setup. Configure all environment variables in the deployment environment and ensure MongoDB is reachable from the application.

For Cloudinary uploads, provide valid cloud name, API key, and API secret values.

## License

This project uses the ISC license.
