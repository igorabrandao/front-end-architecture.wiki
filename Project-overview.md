# Front-end architecture Documentation

Front-end architecture contains a clean, modern, responsive and flexible admin template based on Angular 7+ and bootstrap 4. The Angular CLI 7.2.2 makes it easy to maintain this application. Front-end architecture Angular 7+ template comes with AOT and Lazy Loading.

With AOT, the browser downloads a pre-compiled version of the application. The browser loads executable code so it can render the application immediately, without waiting to compile the app first. With Lazy Loading, it allows you to load JavaScript components asynchronously when a specific route is activated.

#### Dependencies and Support[](#getting-started)

\- used latest node.js and angular-cli

#### Dependencies

*   [Angular 7+](https://angular.io/)
*   [Angular CLI 7.2.2](https://cli.angular.io/)
*   [Bootstrap 4](https://getbootstrap.com/docs/4.0)
*   [@ng-bootstrap@4.0.1](https://ng-bootstrap.github.io)
*   [jQuery v3.3.1](https://jquery.com/)
*   [Sass](https://sass-lang.com/)

#### Bowser Support

*   IE10+
*   FireFox
*   Chrome
*   Opera
*   Safari

### Getting started[](#file-structure)

Front-end architecture is fully responsive bootstrap 4 admin template for your complete need.

#### Installing Global Packages

*   **Node.js and NPM :**You can download Node.js from [NODE JS](https://nodejs.org). NPM comes bundled with Node.js.
*   **angular-cli :**You can install angular-cli by executing from your terminal npm install -g @angular/cli . More details can be found here [Angular CLI](https://github.com/angular/angular-cli).

#### Installing The NPM Packages to Project

*   Before proceeding you'll need to install npm packages. You can do this by running **npm install** from the root of your project to install all the necessary dependencies.

#### Development Server

*   Run **ng serve** or **ng serve -o** for a dev server. Navigate to http://localhost:4200/ . The app will automatically reload if you change any of the source files.

#### Code Scaffolding's

*   Run **ng g m module-name** to generate a new module.
*   Run **ng g c component-name** to generate a new component. You can also use **ng g directive/pipe/service/class**

#### Building

*   Run **ng build --prod --aot** to build the project. The build will be stored in the **dist/** directory. Use the **\--prod** flag for a production build.