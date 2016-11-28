# Project Set-up

- Open terminal and clone our repository `git clone git@github.com:frenZone/frenZone.git`
- Enter the cloned repository `cd frenzone`
- Install all dependencies for the repository `npm install`
- Download and Install Postgres https://www.postgresql.org/download/
- Once downloaded, In your frenzone directory, type `psql`
- Create a user with password `CREATE USER instauser WITH PASSWORD 'password';`
- Create a database `CREATE DATABASE instadata WITH OWNER instauser;`
- In a separate terminal window, migrate database `sequelize db:migrate`
- Initiate on `npm start`
- Navigate to localhost:8080 in your browser to begin using frenzone
- API hit occurs at `/api/write` and re-directs to default home page

# Packages:

npm(1) -- a JavaScript package manager

Information & Documentation: https://www.npmjs.com/

GitHub: https://github.com/npm/npm

# Database:

Postgres 9.6.0

Information & Documentation: https://www.postgresql.org/docs/9.6/static/release-9-6.html

# ORM:

Sequelize v3 & Sequelize Command Line Interface (CLI)

Information & Documentation: http://docs.sequelizejs.com/en/v3/

GitHub: https://github.com/sequelize/cli

# Front-End framework:

Angular 1.5.0

Information & Documentation: https://angularjs.org/

Contact GitHub API Training Shop Blog About
