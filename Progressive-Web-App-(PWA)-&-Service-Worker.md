Application runs as a Progressive Web App (PWA) for some native mobile phone app capabilities (such as offline). To be a PWA a service worker (SW) is required to route request and store objects in the client's storage.

- Workbox

To edit SW:
  - make changes to sw.js
  - install workbox `npm install workbox-cli --global` if you don't have it
  - run `workbox injectManifest marineplanner-core/apps/hnfp/hnfp/workbox-config.js` 
    - workbox uses the settings in workbox-config.js to compile assests to be precached into the file sw.min.js

...	