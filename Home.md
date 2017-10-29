Welcome to the Privacy Badger wiki!

## FAQ

Also see the [FAQ on Privacy Badger's homepage](https://www.eff.org/privacybadger#badger-faq-header).

### Why isn't my Badger learning to block anything?

Privacy Badger does not learn in Private Browsing / Incognito modes.

### Does Privacy Badger still work when blocking third-party cookies in the browser?

Yes! Privacy Badger shouldn't be much affected by blocking third-party cookies in your browser. Even though cookies from third-party domains get rejected, third parties still try to set cookies, which Privacy Badger gets to see and learn from.

Also note that cookies are one of many ways you can be tracked across the Web. For Privacy Badger, this means cookies are one of a few ways Badger learns which domains track you across the Web. At the moment, Privacy Badger also looks at localStorage-based tracking and tries to detect canvas fingerprinting. This list should grow in the future.

### Is Privacy Badger compatible with other privacy extensions and/or ad blockers?

Privacy Badger should work well in combination with other blockers. The major difference between using Badger on its own and using Badger with other blockers is that your Badger will learn to block fewer domains when used with other blockers. This is fine: Privacy Badger will be there to catch whatever the list-based blockers let through.

### Why does my browser connect to `fastly.com` on startup after installing Privacy Badger?

Fastly is EFF's CDN. Privacy Badger pings the EFF for the following resources, to ensure that the information in them is fresh even if there hasn't been a new Privacy Badger release in a while:
```
https://www.eff.org/files/dnt-policies.json
https://www.eff.org/files/cookieblocklist.txt
```
The EFF does not set cookies or retain IP addresses for these queries.

### Why am I getting a "This extension failed to redirect a network request to ..." warning in Chrome?

When two extensions try to modify the same request in different ways in Chrome, only the more recently installed extension will succeed. There shouldn't be any actual problem here, just a common cosmetic issue in Chrome that should go away after the first time you see it.