# 1.0.0-alpha.x

## Planned release: xxx xxxx
- [ ] Filter stories by author and extend it so that on select of author anywhere in site shows public stories by author
- [ ] Add tests cases 
- [ ] Allow ability to create groups (public/invite only) and have members join them
- [ ] Allow ability to create challenges / events
- [ ] Invite others to collaborate in creating story -- unlock a story
- [ ] When you unlock a story you can set a time and date as for how long it stays open for
- [ ] Add ability to lock a story so no more contributions can be made to it who is not the owner
- [ ] Allow users to like stories / pages
- [ ] Allow ability to add tags / keywords to story
- [ ] Add appropriate indexes to Firestore database
- [ ] Create script to easily rebuild Firestore database
- [ ] Allow user to set cover to story in story details page
- [ ] Add validation into file uploads (file size, image dimensions)
- [ ] Add links and transitions in Medium viewer to switch between images and words
- [ ] Add next and previous arrows to quickly switch between pages in the Medium viewer (low priority for now)
- [ ] review Vue SFC to see if any components can be marked as functional components: https://vuejs.org/v2/guide/render-
function.html#Functional-Components
- [ ] Add a list of preview images for collaborations under the main story panel
- [ ] change the page details page so that no more tabs but just image and card with summary and title to book 
- [ ] if exits use the ebook cover when there is no image uploaded: https://groups.google.com/forum/#!searchin/epubjs/width%7Csort:date/epubjs/v99Ii2C3jc0/MYDsy00mCgAJ
- [ ] support upload pdf as well
- [ ] fix problem with small images and generating thumbs...image becomes blurred
- [ ] media dialog shouldnt auto open when switching between pages / chapters

# 1.0.0-alpha.4

## Planned release: November 2018
- [ ]  Move all firebase DAO classes from service folder into api folder
- [x] Refactor Vuex files from using classic mode to module mode
   * NUXT Implementations auto sets namespace to true
   * if need to call action in another module use namespace and set root to true in dispatch call
   * if need to reference the root state it is provided in context, using object destructuring you can define it in params { rootState }
- [x] Refactor components so that they follow more closely the recommended style guide in Vue
- [x] Update dependencies to latest versions, including NUXT 2.2, Vue 2.5.1, Webpack 4 and Vuetify, Vuex
- [x] Fix a number of bugs, and breaks due to version update
- [ ] Add file upload for epub formats and pdf
- [x] upgrade to firebase functions 2.1 and node 8 
- [ ] update firebase functions to fix warnings and to use ES6 features
- [x] default display state of medium viewer should be true
- [ ] add additional icons to medium viewer to be able to switch between images and books and update the content window accordingly
- [ ] update the story tabs component by...removing it. No longer have tabs only have an image and rearrange the image around the title and summary so that it is all in one panel
- [ ] fix todo bugs 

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
