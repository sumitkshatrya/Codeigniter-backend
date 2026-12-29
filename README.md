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

Before starting the application, create local environment files from the checked-in placeholder templates (run from the repository root in Git Bash):

```bash
cp .env.example .env
```

On Windows PowerShell, use `Copy-Item` instead of `cp`. Fill the local files with your own development configuration. Set the equivalent environment variables in the deployment provider's environment/secret settings before deploying. Do not commit `.env` files or paste real credentials into documentation.

## Technology

`express` · `mongoose` · `zod` · `jsonwebtoken`

## Verification

Pair with [Codeigniter-frontend](https://github.com/sumitkshatrya/Codeigniter-frontend); use test credentials and verify authentication, user/teacher list access and error responses.

The commands above are defined by the repository. Build and runtime results should be checked in the target environment before deployment.

## Maintenance

Keep changes focused, document configuration requirements, and follow the [commit and review conventions](https://github.com/sumitkshatrya/sumitkshatrya/blob/main/CONTRIBUTING.md). Report reproducible bugs through the repository's issue tracker without including credentials or personal data.
