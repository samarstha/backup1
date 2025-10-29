# Dynamic UI Agent

A Next.js application that creates dynamic user interfaces based on natural language prompts.

## Prerequisites

- Node.js 20 or higher
- PostgreSQL database
- Auth0 account

## Environment Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd fastapps

git checkout dev
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory with the following variables:
```env
# Database Configuration
DATABASE_URL=postgresql://postgres:your_password@localhost:5432/dynamic_ui_agent?schema=public

# Auth0 Configuration
AUTH0_BASE_URL="http://localhost:3000"
AUTH0_CLIENT_ID='your_auth0_client_id'
AUTH0_ISSUER_BASE_URL='your_auth0_domain'
AUTH0_CLIENT_SECRET='your_auth0_client_secret'
AUTH0_SECRET='your_auth0_secret'

# Next App Configuration
NEXT_PUBLIC_BASE_URL="http://localhost:3000"

NODE_ENV=development
```

## Database Setup

1. Create a PostgreSQL database named `dynamic_ui_agent`

2. Push Prisma Schema:
```bash
npx prisma db push
```

3. Generate Prisma client:
```bash
npx prisma generate
```

## Development

1. Start the development server:
```bash
npm run dev
```

2. Open [http://localhost:3000](http://localhost:3000) in your browser
3. Sign in and create a new app(You can find prompt in root of this project with name prompt.txt to get started) 

## Building for Production

1. Build the application:
```bash
npm run build
```

2. Start the production server:
```bash
npm start
```

## Docker Deployment

1. Build the Docker image:
```bash
docker build -t dynamic-ui-agent .
```

2. Run the container:
```bash
docker run -p 3000:3000 dynamic-ui-agent
```

## Kubernetes Deployment

1. Update the Kubernetes configurations in the `k8s` directory with your values

2. Apply the configurations:
```bash
kubectl apply -f k8s/sites-secret.yaml
kubectl apply -f k8s/deployment.yaml
```

## Project Structure

```
├── src/
│   ├── app/              # Next.js app directory
│   ├── components/       # React components
│   ├── utils/           # Utility functions
│   └── services/        # Service layer
├── prisma/              # Database schema and migrations
├── public/             # Static files
└── k8s/               # Kubernetes configurations
```

## Features

- Dynamic UI generation from natural language prompts
- User authentication with Auth0
- Real-time form handling
- Error recovery with retry functionality
- Responsive design
- Dark/Light mode support

## API Endpoints

- `POST /api/apps` - Create a new app
- `GET /api/apps` - Get all apps
- `GET /api/apps/:id` - Get app by ID
- `PUT /api/apps/:id` - Update app
- `DELETE /api/apps/:id` - Delete app
- `POST /api/apps/:id/executions` - Create new execution
- `PATCH /api/apps/:id/executions/:executionId` - Update execution

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support, email [your-email] or open an issue in the repository.
# backup1
