# Requirements

- [node](https://nodejs.org/docs/v0.12.7/) v.0.12.7
- Okta preview account
- Kamu Apps (Local and Staging) added to your Okta preview account, by requesting one of the team members
- Okta certificate hash, by requesting one of the team members the hash. 
- An instance of the Kamu API running, please refer to the [wiki](https://github.com/tw-library/library-api/wiki) on how to get this done.

# Setting up

- download the source code @ https://github.com/tw-library/library-ui
- run `npm install`
- set up environment variable: OKTA_CERT with the Okta certificate hash. `exports OKTA_CERT=<hash>`
-- Actually, in the development environment, if OKTA_CERT is not exported Okta Preview will request user authentication. 
- run `npm run build:env` to setup some configuration information
- run `npm start` and the application should be available at [localhost:9000](http://localhost:9000)

# NPM Tasks

Our project does not use Grunt or Gulp for maintaining its tasks, please refer to the package.json file for further details on the tasks that can be executed.