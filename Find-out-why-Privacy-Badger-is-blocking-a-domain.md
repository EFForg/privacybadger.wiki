Is Privacy Badger breaking a site by blocking too much? This page will help you find out why Privacy Badger learned to block a specific domain. You should follow the instructions here before filing a "broken site" issue report.

# Find the culprit domain
Visit the broken site and open Privacy Badger's popup window. This will show you a list of domains next to sliders set to red, yellow, or green. Most likely, the culprit is one of the "blocked" domains (set to red).

Try toggling individual blocked domains to "allowed," then reload the page. Keep doing so until you find the domain or domains which, when unblocked, allow the page to load correctly.

# Access the snitch map

## 1. Open the Privacy Badger extension background page.

### In Chrome: 
Navigate to `chrome://extensions`, turn on "developer mode" in the top right corner, and then click on the "background page" link in the Privacy Badger panel.
![Accessing the Chrome background page](https://i.imgur.com/Mu79MVm.png)

### In Firefox: 
Navigate to `about:debugging`, and check the box to "Enable add-on debugging."
![Enable extension debugging in Firefox](https://i.imgur.com/v3zCeIv.png)

Scroll down to find the Privacy Badger panel and click "debug." 
![Debug Privacy Badger](https://i.imgur.com/3m0yUSg.png)

This will open up a new window, and might trigger an alert that says "An incoming request to permit remote debugging connection was detected...". Click "OK" to allow the connection.
![Allow incoming request](https://i.imgur.com/oX246gY.png)

## 2. Copy the following JavaScript and paste it into the background page console. 
Replace "XXX" with the culprit domain you discovered above and run it.

```javascript
(function () {
  const STR = getBaseDomain("XXX");
  console.log("**** ACTION_MAP for", STR);
  _.each(badger.storage.getBadgerStorageObject('action_map').getItemClones(), (obj, domain) => {
    if (domain.indexOf(STR) != -1) console.log(domain, JSON.stringify(obj, null, 2));
  });
  console.log("**** SNITCH_MAP for", STR);
  _.each(badger.storage.getBadgerStorageObject('snitch_map').getItemClones(), (sites, domain) => {
    if (domain.indexOf(STR) != -1) console.log(domain, JSON.stringify(sites, null, 2));
  });
}());
```

This should print the decisions your Badger reached for the domain in question and any related domains, as well as the sites where Badger saw these domains perform tracking actions. Please paste this output verbatim into the "broken site" issue template to help us diagnose the issue.