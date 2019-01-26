A reference page to links I have found useful and possibly would need at some future date and also a place to record concepts and design decisions.

## Server Side Rendering
* NUXT docs has a diagram showing what is called when a request is made to the server:
   https://nuxtjs.org/guide#schema
* Vue also has a lifecycle diagram:
   https://vuejs.org/v2/guide/instance.html#Lifecycle-Diagram
* When a page is rendered on the server it could try and make some API calls to other systems depending on how the page is coded. I have a server middleware function that is triggered on reloading the page. This will check to see if the user is still authenticated. I validate the token and if valid I save the UID in the store. I really need the user from DB saved in store as well but I let the client handle this as I don't want the server to be doing this for every request. Therefore when needed I load the user from the DB and save in the store using a MIXIN. But if I put this logic in the created hook then this code is going to try run on the server anyway. You need to put your code you only want running on the client in hooks that are called after the created hook, example beforeMount, mounted, etc. 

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

`firestore-import --accountCredentials <path_to_service-account-credentials.json> --backupFile <path_to_backup_file.json> --prettyPrint`

## Performance Test Tools
* Lighthouse - https://developers.google.com/web/tools/lighthouse/
* Webpage Test - https://www.webpagetest.org/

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
 