The starter supports Continuous integration and delivery pipeline by:
- Installing **only needed dependencies** so it's faster and efficient
- Run linting and unit test and will fail the build if one test failed or any error thrown
- Build the production ready artifact

## Prerequisites
1. NodeJS and npm, using [nvm](https://github.com/creationix/nvm) is recommended
2. Git
3. Any CI servers (Jenkins, Travis, etc)
4. Production `.env` file with `APP_ENV` is set to `production`

## Getting started
1. Clone or pull your project repository and change directory to there
2. Install packages needed for production build
   ```bash
   npm install --production
   ``` 

3. Run test
   ```bash
   npm test -- --ci
   ```   

4. Finally run the build tasks
   ```bash
   npm run build
   ```
   It will create the `coverage` folder and the artifact

5. Now you can get the artifact in `dist` folder and process it further (scan, delivery, deploy and etc.)


> - You don't need `--production` when `NODE_ENV` set to `production`
> - If neither `--production` and `NODE_ENV = production` is specified, then npm will install all dependencies including unneeded development dependencies!

___


## Recommendation
- Adjust your dependencies according to your project needs, so it can boost install time during build process
  - Moves all packages used only during development to `devDependencies`
- Use [gzip extension](https://github.com/ngstarter/gzip-extension) to compress your static assets