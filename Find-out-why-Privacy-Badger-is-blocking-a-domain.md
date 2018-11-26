Is Privacy Badger breaking a site by blocking too much? This page will help you find out why Privacy Badger learned to block a specific domain. You should follow the instructions here before filing a "broken site" issue report.

## 1. Find the culprit domain
Visit the broken site and open Privacy Badger's popup window. This will show you a list of domains next to sliders set to red, yellow, or green. Most likely, the culprit is one of the "blocked" domains (set to red).

Try toggling individual blocked domains to "allowed," then reload the page. Keep doing so until you find the domain or domains which, when unblocked, allow the page to load correctly. This domain is the *probable culprit*, and you'll need it for later.

## 2. Open Privacy Badger's extension background page

### In Chrome: 
Navigate to `chrome://extensions`, turn on "developer mode" in the top right corner, and then click on the "background page" link in Privacy Badger's box.
![Accessing the Chrome background page](https://i.imgur.com/Mu79MVm.png)

### In Firefox: 
Navigate to `about:debugging`, and check the box to "Enable add-on debugging."
![Enable extension debugging in Firefox](https://i.imgur.com/v3zCeIv.png)

Scroll down to find the Privacy Badger panel and click "Debug." 
![Debug Privacy Badger](https://i.imgur.com/3m0yUSg.png)

This will open up a new window, and might trigger an alert that says "An incoming request to permit remote debugging connection was detected...". Click "OK" to allow the connection.
![Allow incoming request](https://i.imgur.com/oX246gY.png)

## 3. Copy the following JavaScript and paste it into the background page console
Replace "XXX" with the culprit domain you discovered above (NOT the domain of the broken site) and run it.

```javascript
(function () {
  const STR = getBaseDomain("XXX");
  let out = [],
    actionMap = badger.storage.getBadgerStorageObject('action_map'),
    snitchMap = badger.storage.getBadgerStorageObject('snitch_map');
  out.push("**** ACTION_MAP for " + STR);
  _.each(actionMap.getItemClones(), (obj, domain) => {
    if (domain.indexOf(STR) != -1) {
      out.push(domain + " " + JSON.stringify(obj, null, 2));
    }
  });
  out.push("**** SNITCH_MAP for " + STR);
  _.each(snitchMap.getItemClones(), (sites, domain) => {
    if (domain.indexOf(STR) != -1) {
      out.push(domain + " " + JSON.stringify(sites, null, 2)); 
    }
  });
  if (out.length == 2) {
    console.log(
      "\n\nNo debug information found ...\n\n" +
      "Please double-check that you put in the correct \"culprit\" domain. " +
      "You want the domain that Badger blocks on the page. " +
      "You don't want the page's own domain.\n\n"
    );
  } else {
    console.log("\n\n" + out.join("\n") + "\n\n");
  }
}());
```

This should print the decisions your Badger reached for the domain in question and any related domains, as well as the sites where Badger saw these domains perform tracking actions.