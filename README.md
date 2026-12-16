# myGuestLink releases

The list of myGuestLink versions that every myGuestLink server (1.2.0 and later) reads once a day to tell the
front desk about a new version, what is new, and to contact its myGuestLink partner for the update.

- `releases.json`: the versions, their dates and notes (English, Greek, German).
- `releases.sig`: LTcom's signature of `releases.json`. Servers ignore a list whose signature does not match.

Published by LTcom with `scripts\publish-release-feed.ps1 -Publish` from the myGuestLink source. Do not edit by hand.
