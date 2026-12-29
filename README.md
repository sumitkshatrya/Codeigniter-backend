# User & Teacher Directory — Backend

Express/MongoDB API with authentication and list routes, JWT and bcrypt-related dependencies, and Zod validation. Despite the repository name, the backend is Node.js rather than PHP CodeIgniter.

## Project structure

- `src/` — Application source

## Run locally

Install Node.js and npm. Use the repository's existing lockfiles and configure any required services before starting.


```bash
git clone https://github.com/sumitkshatrya/Codeigniter-backend.git
cd Codeigniter-backend
```
### Application


```bash
npm install
npm run dev
```
### Configuration

Configure the local backend environment based on the service initialization and configuration modules. Use a development MongoDB database, a unique local signing secret where JWT is used, and sandbox credentials for third-party integrations. Do not copy production credentials into the project or commit local `.env` files.

## Technology

`express` · `mongoose` · `zod` · `jsonwebtoken`

## Verification

Pair with [Codeigniter-frontend](https://github.com/sumitkshatrya/Codeigniter-frontend); use test credentials and verify authentication, user/teacher list access and error responses.

The commands above are defined by the repository. Build and runtime results should be checked in the target environment before deployment.

## Maintenance

Keep changes focused, document configuration requirements, and follow the [commit and review conventions](https://github.com/sumitkshatrya/sumitkshatrya/blob/main/CONTRIBUTING.md). Report reproducible bugs through the repository's issue tracker without including credentials or personal data.
