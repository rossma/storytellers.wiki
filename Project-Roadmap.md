# 1.0.0-alpha.x

## Planned release: xxx xxxx
- [ ] Allow for users to follow other users
- [ ] Allow ability to create groups (public/invite only) and have members join them
- [ ] Allow ability to create challenges / events
- [ ] Invite others to collaborate in creating story
  * Author should be able to edit a page attribute after it has been published by "unlocking" it. When this is done other users can upload media files for it. 
  * Authors can choose to lock a page once unlocked preventing anymore users collaborating
  * When you unlock a story you can also set a time and date as for how long it stays open for -- useful for when creating events / challenges?
the link it publishes to add the index
- [ ] Add a list of preview images for collaborations under the main story page panel
- [ ] fix problem with small images and generating thumbs...image becomes blurred
- [ ] remove toastr and add own service that displays vuetify snackbox
- [ ] Add tests cases 
- [x] connect.session() MemoryStore is not designed for production. 
  * For my purposes I can ignore this but to use in production I would need to choose a session store.
  * https://github.com/expressjs/session#compatible-session-stores
  * memcache seems to fit for my purposes and seems easy enough to setup in heroku. To add an addon (even if free) in Heroku I need to verify my account by adding a credit card details. 
  * https://devcenter.heroku.com/articles/expressjs-memcache#adding-caching-to-express
- [ ] Add listener in backend functions project that updates all collections when common fields like user display name changes
- [ ] Configure pages to be prefetched instead of everything loading first time: https://github.com/nuxt/nuxt.js/issues/1838

# [1.0.0-alpha.6](https://github.com/rossma/storytellers/projects/2)

## Planned release: March 2019
- [ ] Allow a users profile to be private or public
- [x] Allow ability to add tags / keywords to published pages 
  * [#14](https://github.com/rossma/storytellers/issues/14)
- [x] Configure PWA module
  * [#18](https://github.com/rossma/storytellers/issues/18) 
- [x] Lint and prettier cleanup in UI project
  * [#16](https://github.com/rossma/storytellers/issues/16)
- [ ] Add search bar to the main home page to search on keywords, authors, etc
  * [#15](https://github.com/rossma/storytellers/issues/15)
- [ ] update Firebase functions to use ES6 features
  * [21](https://github.com/rossma/storytellers/issues/21)

# 1.0.0-alpha.5

## Planned release: January 2019
- [x] add pdf viewer and file upload
- [x] trim email and passwords on login page before submitting form
- [x] prevent users from being able to add pages and chapters to stories where the story is not owned by them
- [x] add user profile summary to side bar drawer
- [x] add side bar state to vuex store
- [x] add firebase-admin to the server bundle of the app and refactor the server middleware so that on page reload the server code would validate the token in cookie using firebase admin and set the user in vuex store. This requires configuring webpack settings in nuxt.config so that firebase code is different depending on if called from web (firebase app) or from server (firebase admin).  
- [x] convert all event names to kebab-case. https://vuejs.org/v2/guide/components-custom-events.html
   V-on event listeners inside DOM templates will be automatically transformed to lowercase (due to HTML’s case-insensitivity), so v-on:myEvent would become v-on:myevent – making myEvent impossible to listen to.
- [x] Add like button to pages
- [x] Add comments dialog to pages
- [x] Add author profile page
- [x] Replace console.log with npm debug module: https://github.com/visionmedia/debug

# 1.0.0-alpha.4

## Planned release: November 2018
- [x]  Move all firebase DAO classes from service folder into api folder
- [x] Refactor Vuex files from using classic mode to module mode
   * NUXT Implementations auto sets namespace to true
   * if need to call action in another module use namespace and set root to true in dispatch call
   * if need to reference the root state it is provided in context, using object destructuring you can define it in params { rootState }
- [x] Refactor components so that they follow more closely the recommended style guide in Vue
- [x] Update dependencies to latest versions, including NUXT 2.2, Vue 2.5.1, Webpack 4 and Vuetify, Vuex
- [x] Fix a number of bugs, and breaks due to version update
- [x] Add file upload for epub formats
- [x] upgrade to firebase functions 2.1 and node 8 
- [x] default display state of medium viewer should be true
- [x] add additional icons to medium viewer to be able to switch between images and books and update the content window accordingly
- [x] update the story tabs component by...removing it. No longer have tabs only have an image
- [x] Allow user to set cover to story in story details page
- [x] Add validation into file uploads (file size, image dimensions)
- [x] Add links and transitions in Medium viewer to switch between images and words
- [x] Create script to easily rebuild Firestore database
  * install either the node-firestore-backup module or firestore-import-export to handle this
  * https://github.com/steadyequipment/node-firestore-backup
  * https://github.com/jloosli/node-firestore-import-export
- [x] Add appropriate indexes to Firestore database
   * this has already been done in some places as Firebase prompts whenever it thinks it needs and recommends following 

# 1.0.0-alpha.3

## Planned release: February 2018
- [x] Add ability to add/edit pages and the uploaded documents related to it
- [x] Add ability to add/edit chapters as well as the pages and the uploaded documents related to them
- [x] Replace existing fetch (https://developers.google.com/web/updates/2015/03/introduction-to-fetch?hl=en) calls in signin.vue with axios (https://github.com/axios/axios) or more accurately nuxt axios module (https://github.com/nuxt-community/axios-module). Currently saving the user in Vuex store and in the session. Works ok but not if I plan to keep the user signed in at all times. I would like to store user token in a cookie so that I can retrieve it from the server side if needs be. 

# 1.0.0-alpha.2

## Planned release: January 2018
- [x] Add ability to edit existing story
- [x] Add ability to delete story and a firebase function to delete rows from all other tables referencing story and remove the uploaded files from storage for that story. Replace existing firebase functions with new project that handles multiples functions.
- [x] In story details show image thumbnail and onclick display in dialog
- [x] Replace existing alerts logic with vue-toasted so that we get rid of a lot of alert markup code in our pages and provide a plugin that handles displaying alerts

# 1.0.0-alpha.1

## Planned release: December 2017
- [x] Story details screen
- [x] Init Story nav bar with chapters and pages on creation and details and allow user to add / remove chapters / pages. Move summary into left nav as well
- [x] Refactor code to make use of components and reuse them in the different pages
- [x] Apply vue-eslint-parser and update code to adhere to the recommended vue style guide
- [x] Update Vue, NUXT and Vuetify (and all other dependencies) to latest versions 
- [x] Move all DB access into dedicated shared service classes
- [x] Deploy app to heroku server
