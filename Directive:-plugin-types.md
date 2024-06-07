## Overview

> [!CAUTION]
> **Obsolete:** Between 2013–2014, browser vendors announced deprecations of [Netscape Plugin API][npapi] (NPAPI) plugins.
>
> Google removed all NPAPI support from Chromium in September 2015. Google offered the [Pepper Plugin API][ppapi] (PPAPI) as an alternative for plugins like Adobe Flash, but that was deprecated in 2017 and removed in August 2022.
>
> Mozilla removed support for everything except for Adobe Flash from Firefox 52 in 2017, and removed all NSAPI support from the Firefox 78 ESR release in October 2021.
>
> Apple removed support for everything except for Adobe Flash from Safari 12 in 2018, and removed all NSAPI support from Safari 14 in September 2020.

The `plugin-types` directive was meant to be paired with the [[ object-src | Directive: object-src ]] directive to restrict which plugin media types (née mime types) could be embedded in <[object]>, <[embed]>, and <[applet]> HTML elements.

Instantiation of <[object]>, <[embed]>, and <[applet]> HTML elements will fail if:

* the element to load does not declare a valid MIME type,
* the declared type does not match one of specified types in the `plugin-types` directive,
* the fetched resource does not match the declared type.

**Affects:** <[object]>; <[embed]>; <[applet]>

Required reading:

* [Can I use `plugin-types`?]
* [MDN Web Docs reference]

## Usage examples

Accepts one or more [media types][iana-media-types].

```formatted
plugin-types application/pdf application/x-shockwave-flash
```

## Fallbacks

:x: `plugin-types` **does not** fallback to `default-src`.

## Possible errors

> [ERROR] directive `plugin-types` is obsolete; remove this directive from the policy

If `plugin-types` is part of the CSP policy, this error will be returned _no matter what_. Resolve this by removing the `plugin-types` directive from the CSP policy.

> [ERROR] directive `plugin-types` has an invalid value

The `plugin-types` directive allowed only _real_ media types (née mime types). The official list of media types is provided by the [IANA][iana-media-types]. While the specific _values_ are not evaluated, the type (e.g., `application`, `text`, `video`) is evaluated as one of the official types, and the sub-type (e.g., `pdf`, `plain`, `m4v`) is evaluated against a regular expression of allowable characters.

In this case, the media type(s) used for the `plugin-types` directive contains one or more of these errors. Check for misspellings or wildcard (`*`) characters.

## For developers

### ABNF ([CSP3])

None. Removed in CSP Level 3.

### Type

* [media-type-list](https://www.w3.org/TR/CSP2/#media-type-list) in CSP2

## References

* [CSP Level 2 reference]
* [MDN Web Docs reference]
* [Can I use `plugin-types`?]

[applet]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/applet
[Can I use `plugin-types`?]: https://caniuse.com/mdn-http_headers_content-security-policy_plugin-types
[CSP Level 2 reference]: https://www.w3.org/TR/CSP2/#directive-plugin-types
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[embed]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/embed
[iana-media-types]: https://www.iana.org/assignments/media-types/media-types.xhtml
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/plugin-types
[npapi]: https://en.wikipedia.org/wiki/NPAPI
[object]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/object
[ppapi]: https://en.wikipedia.org/wiki/Google_Native_Client
