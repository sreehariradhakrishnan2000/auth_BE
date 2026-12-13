# auth_BE

Authentication API built with Node.js, Express 5 and PostgreSQL. A learning project that pairs with [auth-ui](https://github.com/sreehariradhakrishnan2000/auth-ui).

## Features

- User registration with bcrypt password hashing
- Login that returns a JWT valid for 1 hour, with the user's role

## Endpoints

| Method | Path | Body |
| --- | --- | --- |
| POST | `/api/auth/register` | name, email, password, role |
| POST | `/api/auth/login` | email, password |

## Run locally

1. Create a PostgreSQL database named `LoginPage` with a `users` table (id, name, email, password, role).
2. Add a `.env` file with `DB_PASSWORD` and `SECRET_KEY`. Do not commit it.
3. Run `npm install`, then `npm run dev`. The API starts on port 3000.

## Known limitations

- The role is taken from the registration request, so this is not ready for production use.
- The auth middleware is not implemented yet.
