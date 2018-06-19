# Infinite Scroll

## Design Goals

- Should allow truly infinite scroll in both directions.
- Should allow the UA to avoid memory issues without sacrificing usability. See [this](https://dannysu.com/2012/07/07/infinite-scroll-memory-optimization/) and [this](https://engineering.linkedin.com/linkedin-ipad-5-techniques-smooth-infinite-scrolling-html5).
- Should support deep linking, with links directly to fragments in any document.
- Should avoid out of context attachment. If I want more content, but by the time it returns my context has changed (the origin of the transition is no longer the bottom document in the subwindow, for example), attaching the new content after the new context would be a bad experience.
- Should return to current scroll position (or at least to the currently viewed document) on back/forward navigation.
- Should provide the user a visual indicator of more content on the way.

## Design Options

### Option 1

My first thought was to add an `attach` data property to content objects to describe how content should be attached:

> Using lynx-docs notation for brevity.

```YAML
content>:
  scope: http://example.com/search-results/
  attach: after
```

But this violates the first design goal above. What if I want to attach some content after the current document but other content before the current document?

### Option 2

Both the link and the resolved content have `attach=after` property.

 (Does this really help? I still need to know that this content needs to be attached below whatever came before, so I should just go ahead and put it on the resolved content.)
- Just the link has an `attach=before|after` property. This seems nice until you realize that the server could respond with anything, and that content may not be appropriate for attachment in that position.
- Both the link and the resolved content have `attach=before|after`. The target can be attached in that manner only if it shares the origin's `attach` value. This has the cost of perhaps unnecessary coupling between origin and target. What if my document can be attached either before or after another document (as would seem likely in an infinite scroll in both directions)?
- The link has `attach=before|after` and the resolved content has an `attach=any` (or something better) to indicate that the origin is in charge. This has the advantage of allowing the content to break out when necessary but puts the origin unambiguously in charge of where to put the content.


