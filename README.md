# Secrets Project

A secure web application that allows users to share secrets anonymously. Built with Node.js, Express, and PostgreSQL, this application demonstrates user authentication, session management, and database operations.

## Features

- **User Authentication**: Secure registration and login system with password hashing using bcrypt
- **Google OAuth Integration**: Users can sign in using their Google accounts
- **Session Management**: Persistent user sessions using Express Session
- **Secret Sharing**: Authenticated users can submit and view their personal secrets
- **Database Integration**: PostgreSQL database for storing user data and secrets
- **Responsive UI**: Clean, modern interface built with EJS templating and Bootstrap

## Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: PostgreSQL
- **Authentication**: Passport.js (Local & Google OAuth strategies)
- **Security**: bcrypt for password hashing, express-session for session management
- **Frontend**: EJS templating engine, Bootstrap for styling
- **Environment**: dotenv for environment variable management

## Prerequisites

Before running this application, make sure you have the following installed:

- Node.js (v14 or higher)
- PostgreSQL
- Git

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd secrets-project
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up the database**
   - Create a PostgreSQL database
   - Run the SQL query from `queries.sql` to add the secrets column:
     ```sql
     ALTER TABLE users ADD COLUMN secret TEXT;
     ```

4. **Environment Configuration**
   Create a `.env` file in the root directory with the following variables:
   ```env
   SESSION_SECRET=your_session_secret_here
   PG_USER=your_postgres_username
   PG_HOST=localhost
   PG_DATABASE=your_database_name
   PG_PASSWORD=your_postgres_password
   PG_PORT=5432
   GOOGLE_CLIENT_ID=your_google_client_id
   GOOGLE_CLIENT_SECRET=your_google_client_secret
   ```

5. **Google OAuth Setup**
   - Go to [Google Cloud Console](https://console.cloud.google.com/)
   - Create a new project or select an existing one
   - Enable the Google+ API
   - Create OAuth 2.0 credentials
   - Add `http://localhost:3000/auth/google/secrets` as an authorized redirect URI

## Usage

1. **Start the application**
   ```bash
   npm start
   ```

2. **Access the application**
   - Open your browser and navigate to `http://localhost:3000`
   - Register a new account or login with existing credentials
   - Use Google OAuth for quick sign-in

3. **Features Available**
   - **Home Page**: Landing page with registration and login options
   - **Registration**: Create a new account with email and password
   - **Login**: Sign in with email/password or Google OAuth
   - **Secrets Page**: View your submitted secret (default secret shown if none submitted)
   - **Submit Secret**: Add a new secret to your account
   - **Logout**: End your current session

## Project Structure

```
secrets-project/
├── css/
│   └── styles.css           # Custom CSS styles
├── partials/
│   ├── footer.ejs           # Footer template
│   └── header.ejs           # Header template
├── public/
│   └── css/
│       └── styles.css       # Public CSS files
├── views/
│   ├── home.ejs             # Home page template
│   ├── login.ejs            # Login page template
│   ├── register.ejs         # Registration page template
│   ├── secrets.ejs          # Secrets display page
│   ├── submit.ejs           # Secret submission page
│   └── partials/
│       ├── footer.ejs       # Footer partial
│       └── header.ejs       # Header partial
├── index.js                 # Main application file
├── package.json             # Project dependencies
└── README.md               # This file
```

## Security Features

- **Password Hashing**: All passwords are hashed using bcrypt with salt rounds
- **Session Security**: Secure session management with configurable secrets
- **Input Validation**: Server-side validation for user inputs
- **Authentication Middleware**: Protected routes require user authentication
- **SQL Injection Prevention**: Parameterized queries using PostgreSQL client

## API Endpoints

| Method | Endpoint | Description | Authentication Required |
|--------|----------|-------------|------------------------|
| GET | `/` | Home page | No |
| GET | `/login` | Login page | No |
| GET | `/register` | Registration page | No |
| GET | `/secrets` | View secrets | Yes |
| GET | `/submit` | Submit secret form | Yes |
| GET | `/logout` | Logout user | Yes |
| GET | `/auth/google` | Google OAuth initiation | No |
| GET | `/auth/google/secrets` | Google OAuth callback | No |
| POST | `/login` | Process login | No |
| POST | `/register` | Process registration | No |
| POST | `/submit` | Process secret submission | Yes |

## Development

- Express.js server setup and routing
- Database integration with PostgreSQL
- User authentication and authorization
- Session management
- OAuth integration
- Template rendering with EJS
- Password security with bcrypt

## License

This project is for educational purposes. Please ensure you comply with all applicable terms and conditions when using third-party services like Google OAuth.

## Contributing

This is an educational project. Feel free to fork and modify for your own learning purposes.

