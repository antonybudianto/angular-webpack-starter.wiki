### Angular CLI ?

This starter is not created to compete with official CLI and I recommend you to try [Angular CLI](https://github.com/angular/angular-cli). I made the starter with similar structure to ease migration.

For those who're **new** to Angular, then CLI is for you. 

For those who're already **experienced** in Angular, and like to craft-your-own, customize, or CLI lacking some features but can do nothing, starters are more suitable for you.


### Clone or download the starter?
Simple. 
**Clone** is only for collaborators since they need `.git` history, or you need specific branch.
**Download** is for general purpose use.

Download from [releases](https://github.com/antonybudianto/angular-webpack-starter/releases) page is highly recommended.

### Is it production ready?
The starter is ready for production bundling using AoT compilation, Lazy-loading, and Tree-shaking support

###  Adding global CSS/JS packages
- You can import them in `src/app/vendor.ts`
```ts

// Pre-included example
import 'bootstrap/dist/css/bootstrap.css';
import 'font-awesome/css/font-awesome.css';
import 'jquery';
import 'bootstrap/dist/js/bootstrap';
```

### Adding modular JS package like lodash, etc from npm
- Just do `npm install --save <package-name>`
- Install the typing with `npm install -D @types/<package-name>`
- Then just import the package in your TypeScript file

    ```ts
    // Example
    import { filter } from 'lodash';
    ```


### Any files that I can delete from the starter?
Yes, you can remove these since it's only used for starter CI:
- .env.travis
- .travis.yml
- appveyor.yml