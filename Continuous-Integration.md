The starter supports Continuous integration and delivery pipeline by:
- Run linting and unit test and will fail the build if one test failed or any error thrown
- Build the production ready artifact

## Prerequisites
1. NodeJS and npm, using [nvm](https://github.com/creationix/nvm) is recommended
2. Git
3. Any CI servers (Jenkins, Travis, etc)
4. Production `.env` file with `APP_ENV` is set to `production`

## Getting started
1. Clone or pull your project repository and change directory to there
2. Install packages
   ```bash
   npm install
   ``` 

3. Run test
   ```bash
   npm test -- --ci
   ```   

4. Prune non-production packages

   Optional step, but nice to make sure you can still build with just `npm i --production` later
   ```bash
   npm prune --production
   ```

5. Finally run the build tasks
   ```bash
   npm run build
   ```
   It will create the `coverage` folder and the artifact

6. Now you can get the artifact in `dist` folder and process it further (scan, delivery, deploy and etc.)


___