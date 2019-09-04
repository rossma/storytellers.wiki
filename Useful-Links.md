A reference page to links I have found useful and possibly would need at some future date and also a place to record concepts and design decisions.

## Server Side Rendering
* NUXT docs has a diagram showing what is called when a request is made to the server:
   https://nuxtjs.org/guide#schema
* Vue also has a lifecycle diagram:
   https://vuejs.org/v2/guide/instance.html#Lifecycle-Diagram
* When a page is rendered on the server it could try and make some API calls to other systems depending on how the page is coded. I have a server middleware function that is triggered on reloading the page. This will check to see if the user is still authenticated. I validate the token and if valid I save the UID in the store. I really need the user from DB saved in store as well but I let the client handle this as I don't want the server to be doing this for every request. Therefore when needed I load the user from the DB and save in the store using a MIXIN. But if I put this logic in the created hook then this code is going to try run on the server anyway. You need to put your code you only want running on the client in hooks that are called after the created hook, example **beforeMount**, **mounted**, etc.
* Nuxt.js allows you to define [JavaScript Plugins](https://nuxtjs.org/guide/plugins/ ) to be run before instantiating the root Vue.js Application. You can configure these plugins to run on server and client side or just one or the the other. You could also stick to a certain file name convention to configure which script is run on client / server / both.  

## Client / Server
* Make API calls from client and server 
  - https://www.npmjs.com/package/isomorphic-fetch
* Axios can also
  - https://www.axios.com/

## Slots
https://vuejs.org/v2/guide/components-slots.html#ad
TODO...add some examples

## Functional Components
https://vuejs.org/v2/guide/render-function.html#Functional-Components
Functional components are stateless (no reactive data) and instanceless (no this context), very much only functions with some props, i.e.:
* don't manage any state
* don't watch any state passed to it
* have no lifecycle methods

Advantages:
* Cheaper to render
* Good for wrapper components:
  - Programmatically choose one of several other components to delegate to
  - Manipulate children, props, or data before passing them on to a child component

Side effects:
* Don't show up in Vue dev tools component tree

## NUXT asyncData and fetch methods
* asyncData - https://nuxtjs.org/api/
* fetch - https://nuxtjs.org/api/pages-fetch

## Sensitive Data
You don't want to commit sensitive data to your Git repo or store within your client libs but how do you deploy sensitive data to your server, for example on Heroku? Currently the backend and ui both reference service account permissions used within firebase-admin. Why does ui need this? It only uses it in the server bundle for server side middleware that is used on page reload to check users authentication status. 
* never commit the service account key to git
* use environment variables and set these locally and within Heroku:
  process.env.FIREBASE_SERVICE_ACCOUNT_CONFIG: require('./service-account-credentials.json')
* More info:
 - https://firebase.google.com/docs/functions/config-env

## Firestore backup and restore
Install either the node-firestore-backup module or firestore-import-export to handle this
  * https://github.com/steadyequipment/node-firestore-backup
  * https://github.com/jloosli/node-firestore-import-export
Example using firestore-import-export:

`sudo npm install -g node-firestore-import-export`

`firestore-export --accountCredentials <path_to_service-account-credentials.json> --backupFile <path_to_backup_file.json> --prettyPrint`

`firestore-import --accountCredentials <path_to_service-account-credentials.json> --backupFile <path_to_backup_file.json>`

## Performance Test Tools

### Lighthouse
https://developers.google.com/web/tools/lighthouse/

Lighthouse is an open-source, automated tool for improving the quality of web pages. You can run it against any web page, public or requiring authentication. It has audits for performance, accessibility, progressive web apps, and more.

You can run Lighthouse in Chrome DevTools, from the command line, or as a Node module. You give Lighthouse a URL to audit, it runs a series of audits against the page, and then it generates a report on how well the page did. From there, use the failing audits as indicators on how to improve the page. Each audit has a reference doc explaining why the audit is important, as well as how to fix it.

#### node module
https://www.npmjs.com/package/lighthouse

* Requires installation of Google Chrome for Desktop and Node
* npm install -g lighthouse
* To see audit options: lighthouse --help
* To run an audit: lighthouse <url>
* Lighthouse can produce a report as JSON or HTML. Specify output format and save report to specific location: lighthouse --output html --output-path ./report.html
* Run analysis and view report in browser: lighthouse <url> view

Online Viewer
Running Lighthouse with the --output=json flag generates a json dump of the run. You can view this report online by visiting https://googlechrome.github.io/lighthouse/viewer/ and dragging the file onto the app. You can also use the "Export" button from the top of any Lighthouse HTML report and open the report in the Lighthouse Viewer.

Test behind authentication
https://github.com/GoogleChrome/lighthouse/issues/1418

/path/to/chrome --remote-debugging-port=9222 # login to your app
lighthouse --port=9222 --disable-storage-reset https://url-to-your-app.com


### Webpage Test
https://www.webpagetest.org/

## Logger
You can use the following module for enabling debugging:
https://www.npmjs.com/package/debug
* Configure using environment variables
* Can add to dotenv files too
* Examples: DEBUG=app* 
  - this would enable debugging for all loggers whose names start with app:*
* Config is stored in localStorage so if you make changes to it be sure to clear out localStorage or follow instructions outlined in homepage of module 

For server side logging you can use this module:
* https://www.npmjs.com/package/consola

## Linting
When you create a NUXT project using their [scaffolding tool](https://github.com/nuxt/create-nuxt-app) you can choose Linting and code formatting options. This tool will create an eslintrc.js file with plugins you have chosen. For the storytellers application I chose the Prettier and Vue eslint plugins both with recommended lint rules.

You can run eslint commands to check and fix problems and you can also install plugins for your IDE. In WebStorm or IntelliJ I installed ESLint plugin and then point the configuration file setting to the .eslintrc.js file in my project. Now IntelliJ also flags up any problems and I can fix it on the fly while coding.

## PWA - Progressive Web Apps
Useful resources: 
* https://developers.google.com/web/progressive-web-apps/
* https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API
* https://developers.google.com/web/tools/workbox/
* https://developers.google.com/web/tools/chrome-devtools/progressive-web-apps

The storytellers application uses the PWA NUXT module (https://pwa.nuxtjs.org/) to easily support PWA features. There is also a NUXT PWA template to reference: https://github.com/nuxt-community/pwa-template

## Analytics
Firebase Console has Analytics you can set up for iOS / Android or Unity applications. To setup for web application you can use Google Analytics: https://analytics.google.com/analytics/

Here's a link that can be used to start monitoring your web application in Google Analytics as well as linking it to your Firebase project: https://support.google.com/analytics/answer/2587086?hl=en  

## Firestore Design Considerations
### Storing Keywords / Tags
Firestore as the ability to query for elements within arrays using the new "array-contains" feature. This means you can keep your elements as an array, and easily query:
* https://firebase.googleblog.com/2018/08/better-arrays-in-cloud-firestore.html

### Reference Data Type
https://firebase.google.com/docs/firestore/manage-data/data-types

What is Firestore reference data type good for?
https://stackoverflow.com/questions/46568850/what-is-firestore-reference-data-type-good-for

It's like a foreign key. The reference attribute doesn't return the data of the reference doc though. For example, I have a list of products, with a userRef reference as one of the attributes on the product. Getting the list of products, gives me the reference of the user that created that product. But it doesn't give me the details of the user in that reference. I've used other back end as a services with pointers before that have a "populate: true" flag that gives the user details back instead of just the reference id of the user, which would be great to have here (hopefully a future improvement).

Below is some example code that I used to set the reference as well as get the collection of products list then get the user details from the user reference id given.

Set a reference on a collection:

`let data = {`
  `name: 'productName',`
  `size: 'medium',`
  `userRef: db.doc('users/' + firebase.auth().currentUser.uid)`
`};`
`db.collection('products').add(data);`

Get a collection (products) and all references on each document (user details):

`db.collection('products').get()`
    `.then(res => {`
      `vm.mainListItems = [];`
      `res.forEach(doc => {`
        `let newItem = doc.data();`
        `newItem.id = doc.id;`
        `if (newItem.userRef) {`
          `newItem.userRef.get()`
          `.then(res => { `
            `newItem.userData = res.data() `
            `vm.mainListItems.push(newItem);`
          `})`
          `.catch(err => console.error(err));`
        `} else {`
          `vm.mainListItems.push(newItem);  `
        `}`

      `});`
    `})`
    `.catch(err => { console.error(err) });`


## Cache
### Session Store
The following error message occurs on the Heroku server:
* connect.session() MemoryStore is not designed for production. 

For my playground purposes I can ignore this but to use in production I would need to choose a session store: 
  * https://github.com/expressjs/session#compatible-session-stores
  * memcache seems to fit for my purposes and seems easy enough to setup in heroku. To add an addon (even if free) in Heroku I need to verify my account by adding a credit card details. 
  * https://devcenter.heroku.com/articles/expressjs-memcache#adding-caching-to-express

## Licensing
### [Creative Commons](https://creativecommons.org/)
Creative Commons helps you legally share your knowledge and creativity to build a more equitable, accessible, and innovative world. We unlock the full potential of the internet to drive a new era of development, growth and productivity.

## Enhanced eBooks in the browser
### [epub.js](https://github.com/futurepress/epub.js/)
Epub.js is a JavaScript library for rendering ePub documents in the browser, across many devices.

Epub.js provides an interface for common ebook functions (such as rendering, persistence and pagination) without the need to develop a dedicated application or plugin.

## Rich Text editor
### [Quilljs](https://quilljs.com/)
Quilljs is a free, open source WYSIWYG editor built for the modern web.

Getting start I am using the [vue-quill-editor](https://github.com/surmon-china/vue-quill-editor) even though it seems maintenance has stopped on this things. I just want to get it to work for now. 

Speaking of which, getting it to work:
https://github.com/surmon-china/vue-quill-editor/issues/171

## ES Modules (ESM)
An ES6 module is a file containing JS code. There’s no special module keyword; a module mostly reads just like a script. There are two differences.

* ES6 modules are automatically strict-mode code, even if you don’t write "use strict"; in them.
* You can use import and export in modules.

### Importing
Importing modules
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import

### NUXT
NUXT from 2.4 now fully supports ES Modules, you can now use export/import syntax in nuxt.config.js, serverMiddleware and modules. However if you use node to run your server than it won't work because node.js doesn't fully support ESM. To get your NUXT app working with ESM Modules you would need to preload the ESM module:
* https://nodejs.org/api/cli.html#cli_r_require_module

## Vue.compile(template)
https://vuejs.org/v2/api/#Vue-compile
Dynamically rendering arbitrary HTML on your website can be very dangerous because it can easily lead to XSS vulnerabilities. Only use HTML interpolation on trusted content and never on user-provided content.

[v-html](https://vuejs.org/v2/api/#v-html) and [v-runtime-template](https://github.com/alexjoverm/v-runtime-template) but I would guess use with caution?

### Dynamic Components
https://vuejs.org/v2/guide/components.html#Dynamic-Components

You would need to pre compile template or compile the template on the fly when page is loaded otherwise you would get this warning message:
> You are using the runtime-only build of Vue where the template compiler is not available. 
> Either pre-compile the templates into render functions, 
> or use the compiler-included build.

You would also need to configure webpack to be able to find vue instance

nuxt.config.js

{
  build: {
    extend(config, { isDev, isClient }) {
      config.resolve.alias["vue"] = "vue/dist/vue.common";

## Typescript support
https://nuxtjs.org/guide/typescript/

I might want to revisit this again but my first attempt ended in failure. I spent a couple of days trying to get the project to compile in TS. A few things I learnt along the way, something to remember when running the app using node (nodemon -r esm server/index.ts --watch server / nodemon server/index.ts --watch server) node uses commonjs on server side and therefore I set the mode in tsconfig to commonjs but then was getting other errors about importing modules, whereas most examples use esnext...which gives me other issues when running in node like above and not the nuxt script. 

### Prerequisites
* [Vue property decorator](https://github.com/kaorun343/vue-property-decorator)
* [Vue class component](https://github.com/vuejs/vue-class-component)
  * [Javascript decorators](https://github.com/tc39/proposal-decorators)

## Errors
### System file watch limit
Error: ENOSPC: System limit for number of file watchers reached, watch '/<path>/node_modules/@nuxt/vue-app/template'

https://github.com/guard/listen/wiki/Increasing-the-amount-of-inotify-watchers#the-technical-details

## Firestore
### Transactions and batched writes
https://firebase.google.com/docs/firestore/manage-data/transactions

* Updating data with transactions
  * Set of read and write operations
* Batched writes
  * Only write operations

## Vuetify
### Stylus

If you follow the below instructions here are things to keep in mind:
https://vuetifyjs.com/en/framework/theme#modifying-stylus-variables

* What the above does is copy vuetify css into you page so if you view your source you will see 100+ lines of vuetify css. But what it means is you can use Vuetify classes in your plan html elements, ex: class=".primary" 

* Mentioned you can import the following in your index.js or in my case a layout page you add this (not sure what this is for cause the above pulls everything in anyway): 
  * import 'vuetify/dist/vuetify.min.css'. 

* You can or as a variable inside your custom css, if you look at the page source you will see it declares in the same way:
.header .v-icon {
  color: var(--v-primary-base);
}

* As mentioned in the docs you can override stylus variable, as long as you declare them before the import, inside app.styl:
$body-font-family = 'Open Sans'
$alert-font-size = 18px
@import '~vuetify/src/stylus/main'

# Firebase auth
## Google sign in
https://firebase.google.com/docs/auth/web/google-signin

Some users on Chrome got the following message: 
This browser is not supported or 3rd party cookies and data my be disabled

Related link:
https://developers.google.com/identity/sign-in/web/troubleshooting#third-party_cookies_and_data_blocked

> When enabled, this privacy feature deactivates all cookies and storage within the iframe, which is required by Google to securely authenticate the user.

> One solution is to request users who have disabled third-party data to create an exception for https://accounts.google.com by adding accounts.google.com to the allowed domains. In Chrome, this is done in chrome://settings/content/cookies.

> If many of your users have this feature enabled (some companies enforce this setting for all their employees), another workaround is to implement server-side OAuth 2.0 flows.

# Firebase functions
## Node 8 
Example source: https://github.com/firebase/functions-samples/tree/Node-8

Different export styles used in Node: https://gist.github.com/kimmobrunfeldt/10848413

# PortalVue
https://linusborg.github.io/portal-vue/

PortalVue is a set of two components that allow you to render a component's template (or a part of it) anywhere in the document - even outside the part controlled by your Vue App!

# Force rerender/rebuild component
Sometimes you want a component to be recreated and all lifecycle methods to be called. To do this you can assign a key to the component and then when you want to reconstruct it you assign a unique key
https://michaelnthiessen.com/force-re-render