Background
-------------------------------------------------

Consider a requirement to print a receipt to a printer with or without
first viewing the receipt. We know that different devices have different
printing capabilities. Registers print to a receipt printer that
understands a proprietary media type. Other devices print to a laser printer, where PDFs are more appropriate. Still other user agents may not be set up for background printing, so viewing or downloading a PDF or lynx document may make more sense.

The general problem is that the server is in a position to provide multiple content values. Since, the user or user agent must select one of these values, either the user/agent must provide enough information about its preferences to allow the server to select the content (server-driven negotiation), or the server must describe the content in sufficient detail to enable the user/agent to select the appropriate content (agent-driven negotiation).

Content Negotiation Primer
-------------------------------------------------

### Server-driven (Proactive) Negotiation

With proactive negotiation, the server selects content for the user based on some knowledge of the user's preferences or the user agent's capabilities. In practice, it becomes difficult for a user/agent to describe its preferences in enough detail to make this a useful approach. From the HTTP 1.1 Specification:

> Proactive negotiation has serious disadvantages:
>
>   -  It is impossible for the server to accurately determine what might
>      be "best" for any given user, since that would require complete
>      knowledge of both the capabilities of the user agent and the
>      intended use for the response (e.g., does the user want to view it
>      on screen or print it on paper?);
>
>   -  Having the user agent describe its capabilities in every request
>      can be both very inefficient (given that only a small percentage
>      of responses have multiple representations) and a potential risk
>      to the user's privacy;
>
>   -  It complicates the implementation of an origin server and the
>      algorithms for generating responses to a request; and,
>   -  It limits the reusability of responses for shared caching.
> 
> [HTTP 1.1, Content Negotiation](https://tools.ietf.org/html/rfc7231#page-18)

#### Examples

- HTTP Request Headers Accept, Accept-Charset, Accept-Encoding, and Accept-Language
- HTTP Status 406 (Not Acceptable). The representation may also provide reactive negotiation as a backup by providing a representation that allows content selection (by user or user agent).

### Agent-driven (Reactive) Negotiation

With reactive negotiation, the user/agent selects content based on some knowledge of the characteristics of the available content, the user's preferences, and the user agent's capabilities.

> Reactive negotiation is advantageous when the response would vary
over commonly used dimensions (such as type, language, or encoding),
when the origin server is unable to determine a user agent's
capabilities from examining the request, and generally when public
caches are used to distribute server load and reduce network usage.
>
> Reactive negotiation suffers from the disadvantages of transmitting a
   list of alternatives to the user agent, which degrades user-perceived
   latency if transmitted in the header section, and needing a second
   request to obtain an alternate representation.  Furthermore, this
   specification does not define a mechanism for supporting automatic
   selection, though it does not prevent such a mechanism from being
   developed as an extension.
>
> [HTTP 1.1, Content Negotiation](https://tools.ietf.org/html/rfc7231#page-18)

#### Examples

- HTTP 300 (Multiple Choices). Implicitly cacheable, representation should allow selection (by user or user agent).
- HTML `<video>`, `<audio>`, and `<picture>` with multiple sources and fallback for old browsers.

  ```html
    <video width="320" height="240" controls>
      <source src="movie.mp4" type="video/mp4">
      <source src="movie.ogg" type="video/ogg">
      Your browser does not support the video tag.
    </video>
  ```
  
  ```html
  <picture>
    <source media="(min-width: 650px)" srcset="img_pink_flowers.jpg">
    <source media="(min-width: 465px)" srcset="img_white_flower.jpg">
    <img src="img_orange_flowers.jpg" alt="Flowers" style="width:auto;">
  </picture>
  ```
- HTML `srcset` attribute

HTML allows the user agent to select from multiple sources based on knowledge of the type of content and whether it matches complex `media` queries. For our purposes, it seems much simpler to select content based on the characteristics of that content (its type, width, height, etc.), the purpose of that content (is it intended for the screen or the printer, for example?), and the known capabilities of the user agent.

> In the case where the user is expected to select from a set of content based on his or her own preferences, simply providing multiple links seems adequate. Here we're trying to solve the problem of the user-agent's selection of content on behalf of the user.

Design 
-------------------------------------------------

In all of the options below, the intention is that the server expresses its preferences by ordering content from the most preferred to the least preferred.

All of the options rely on the addition of a `media` property to the `content` hint.

> Using lynx-docs syntax for brevity.

### Option One: Extend Content with Optional Sources

```YAML
>lynx:
  spec.hints: [ content ]
  sources:
    - type: application/x-receipt
      src: ./some.x-receipt
      media: print
    - type: application/pdf
      src: ./some.pdf
      media: print
    - type: application/pdf
      src: ./some.pdf
      media: screen
```

### Option Two: New Hint to Describe a Set of Content

```YAML
>lynx:
  spec.hints: [ content-set ]
  value:
    - '>content':
        type: application/x-receipt
        src: ./some.x-receipt
        media: print
    - '>content':
        type: application/pdf
        src: ./some.pdf
        media: print
    - '>image':
        type: image/xml+svg
        src: ./some.svg
        width: 300
        height: 400
```

### Option Three: Extend Content Hint with Optional Alternates

```YAML
>lynx:
  spec.hints: [ image, content ]
  type: image/xml+svg
  src: ./some.svg
  width: 300
  height: 400
  alternates:
    - '>content':
        type: application/x-receipt
        src: ./some.x-receipt
        media: print
    - '>content':
        type: application/pdf
        src: ./some.pdf
        media: print
```

> In this case, the default value is the fallback. In the other two cases, the fallback is the last item in the array.

Other Anticipated Use Cases
-------------------------------------------------

> We'll document the following use cases using the `content-set` option from above.

### Custom Media

If the `media` property is extensible, we could support the use of custom media values in order to target specific device capabilities. For example, retail registers often have a secondary screen used to prompt the customer for input. If the device doesn't include a customer interface device, the server may present an alternate path through the application.

```YAML
>lynx:
  spec.hints: [ content-set ]
  value:
    - '>content':
        type: application/lynx+json
        src: ./customer-start/
        media: http://example.com/customer-interface-device
    - '>content':
        type: application/lynx+json
        src: ./redirect-to-alternate-flow/
```

If the device understands and supports the `http://example.com/customer-interface-device`, it can select the first content value. All other devices will fallback to the default value.

### Selection of Images for Various Device Pixel Ratios

Mobile devices often use different image assets based on the pixel ratio of the device. iOS applications generally include 1x, 2x, and 3x *scaled* images to support the 3 common pixel ratios on iOS devices. Android devices generally include up to 6 *scaled* images to support various pixel ratios. This pattern could be supported as follows (with the addition of a `scale` property for images):

```YAML
>lynx:
  spec.hints: [ content-set ]
  value:
    - '>image':
        type: image/png
        width: 20
        height: 20
        scale: 3x # Actual images dimensions are 60x60
        src: ./photo@3x.png
    - '>image':
        type: image/png
        width: 20
        height: 20
        scale: 2x # Actual image dimensions are 40x40
        src: ./photo@2x.png
    - '>image':
        type: image/png
        width: 20
        height: 20
        scale: 1x
        src: ./photo.png
```

Devices with high device-pixel ratios can select the appropriately scaled image, falling back to the default image with a scale of 1.
