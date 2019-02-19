# Src/.. Folder Structure

*   src/...
    *   app/...
        *   core/...
           *   auth/...
           *   error/...
           *   models/...
           *   pipes/...
           *   services/...
        *   layout/...
        *   shared/...
        *   theme/...
        *   app.component.scss
        *   app.component.html
        *   app.component.spec.ts
        *   app.component.ts
        *   app.module.ts
        *   app-routing.module.ts
    *   assets/...
        *   *   .gitkeep
    *   environments/...
    *   scss/...
    *   favicon.ico
    *   index.html
    *   main.ts
    *   polyfills.ts
    *   styles.scss
    *   test.ts
    *   tsconfig.{app|spec}.json

### Explanation

Directory/File

Description

**1) src/..**

Main Directory for Production

**2) app/**

Project Root Directory

**3) core/**

Common logic components like - Services, Interface, Pipes, Models and Providers

**4) layout/**

Common Part of Template like - Header, Footer, Sidebar, Configuration, Chat, InnerChat

**5) shared/**

Common Modules and Components like - Cards, Models, Accordion, Directive, Menu

**6) theme/**

Contains whole project separate modules

**7) app/app.component.{ts,html,css,spec.ts}**

Defines the AppComponent along with an HTML template, CSS stylesheet, and a unit test. It is the root component of what will become a tree of nested components as the application evolves.

**8) app.module.ts**

Defines AppModule, the root module that tells Angular how to assemble the application.

**9) app-routing.module.ts**

main routing for lasy loading

**10) assets/**

A folder where you can put images and anything else to be copied wholesale when you build your application.

**11) environments**

This folder contains one file for each of your destination environments, each exporting simple configuration variables to use in your application.

**12) favicon.ico**

Every site wants to look good on the bookmark bar. Get started with your very own Angular icon.

**13) index.html**

The main HTML page that is served when someone visits your site. Most of the time you'll never need to edit it. The CLI automatically adds all js and css files when building your app so you never need to add any **script** or **link** tags here manually.

**14) main.ts**

The main entry point for your app.

**15) polyfills.ts**

Different browsers have different levels of support of the web standards. Polyfills help normalize those differences.

**16) styles.css**

Your **custom/global** styles go here.

**17) test.ts**

This is the main entry point for your unit tests.

**18) tsconfig.app.json**

TypeScript compiler configuration for the Angular app.

**19) tsconfig.spec.json**

for the unit tests.