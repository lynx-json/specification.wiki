# Infinite Scroll

## Design Goals

- Should allow truly infinite scroll in both directions.
- Should allow the UA to avoid memory issues without sacrificing usability. See [this](https://dannysu.com/2012/07/07/infinite-scroll-memory-optimization/) and [this](https://engineering.linkedin.com/linkedin-ipad-5-techniques-smooth-infinite-scrolling-html5).
- Should support deep linking, with links directly to fragments in any document.
- Should avoid out of context attachment. If I want more content, but by the time it returns my context has changed (the origin of the transition is no longer the bottom document in the subwindow, for example), attaching the new content after the new context would be a bad experience.
- Should return to current scroll position (or at least to the currently viewed document) on back/forward navigation.
- Should provide the user a visual indicator of more content on the way.

## Design Options

### Option 1: `attach` metadata on content object

My first thought was to add an `attach` data property to content objects to describe how content should be attached:

> "Origin" refers to the link or submit that initiated the transition. "Target" refers to the targeted content of the link or submit.

```YAML
content>:
  scope: http://example.com/search-results/
  attach: after
```

But this violates the first design goal above. What if I want to attach some content after the origin but other content before the origin?

### Option 2: `attach` metadata on both origin and target

Both the link and the resolved content have `attach=after` property.

Origin:

```YAML
link>:
  href: http://example.com/search-results/?page=2
  attach: after
```

Target:

```YAML
attach: after
">list":
  - ">text": Item 10
  - ">text": Item 11
```

Both the origin and the target have `attach=before|after`. The target can be attached in that manner only if it shares the origin's `attach` value. This has the cost of unnecessary coupling between origin and target. What if my document can be attached either before or after another document (as would seem likely in an infinite scroll in both directions)? It would seem better to leave that decision up to the origin link.

### Option 3: `attach` metadata on the origin only

Origin:

```YAML
link>:
  href: http://example.com/search-results/?page=2
  attach: after
```

Target:

```YAML
">list":
  - ">text": Item 10
  - ">text": Item 11
```

This seems nice until you realize that the server could respond with anything -- and that some content (full-page error messages, for example) may not be appropriate for attachment in that position.

### Option 4: `attach` metadata on both origin and target, take 2

Origin:

```YAML
link>:
  href: http://example.com/search-results/?page=2
  attach: after
```

Target:

```YAML
attach: any
">list":
  - ">text": Item 10
  - ">text": Item 11
```

The origin has `attach=before|after` and the target has an `attach=any` to indicate that the origin is in charge. This has the advantage of allowing the target to break out when necessary but puts the origin fully in charge of where to put the appropriate content.

## Use Cases

> These rely on the Option 4 design above.

### Infinite Scroll

```yaml
">list":
  - ">link":
      spec.visibility: hidden
      attach: before
      follow: display
      href: "../page-1/"
  - ">text": Item 11
  - ">text": Item 12
  - ">text": Item 13
  - ">text": Item 14
  - ">text": Item 15
  - ">text": Item 16
  - ">text": Item 17
  - ">text": Item 18
  - ">text": Item 19
  - ">text": Item 20
  - ">link":
      spec.visibility: hidden
      attach: after
      follow: display
      href: "../page-3/"
```

### Chat

```yaml
">list":
  - ">link":
      spec.visibility: hidden
      attach: before
      follow: 0 # This is not intended to be the real implementation of the polling necessary to complete this.
      href: "../new-messages/?since=message3"
  - ">text": Message 3
  - ">text": Message 2
  - ">text": Message 1
```

## Further Thoughts

A limitation of the ideas sketched out above is that the resulting scroll container lacks container semantics. Since we're just stacking documents in a `content` object, the stack of documents can't be a `table`, `list`, `group`, etc.

The best fallback to infinite scroll is just a set of separate documents with links to each other:

```yaml
">list":
  - ">link":
      href: ../page-one/
  - ">text": 11
  - ">text": 12
  - ">text": 13
  - ">text": 14
  - ">text": 15
  - ">text": 16
  - ">text": 17
  - ">text": 18
  - ">text": 19
  - ">text": 20
  - ">link":
      href: ../page-three/
```

We could solve this problem with custom attachment based on a simple hint:

```yaml
">list":
  spec.hints: [ http://example.com/infinite-scroll-container, list, container ]
  value:
    - ">link":
        spec.hints: [ http://example.com/infinite-scroll-control, link ]
        place: before
        href: ../page-one/
    - ">text": 11
    - ">text": 12
    - ">text": 13
    - ">text": 14
    - ">text": 15
    - ">text": 16
    - ">text": 17
    - ">text": 18
    - ">text": 19
    - ">text": 20
    - ">link":
        spec.hints: [ http://example.com/infinite-scroll-control, link ]
        place: after
        href: ../page-three/
```

I'll work on a proof of concept with this approach.
