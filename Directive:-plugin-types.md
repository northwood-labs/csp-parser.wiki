## Overview

> [!CAUTION]
> **Obsolete:** Between 2013–2014, browser vendors announced deprecations of [Netscape Plugin API][npapi] (NPAPI) plugins.
>
> Google removed all NPAPI support from Chromium in September 2015. Google offered the [Pepper Plugin API][ppapi] (PPAPI) as an alternative for plugins like Adobe Flash, but that was deprecated in 2017 and removed in August 2022.
>
> Mozilla removed support for everything except for Adobe Flash from Firefox 52 in 2017, and removed all NSAPI support from the Firefox 78 ESR release in October 2021.
>
> Apple removed support for everything except for Adobe Flash from Safari 12 in 2018, and removed all NSAPI support from Safari 14 in September 2020.

The `plugin-types` directive was meant to be paired with the `object-src` directive to limit which plugin media types (née mime types) were supported in <[object]>, <[embed]>, and <[applet]> HTML elements.

**Affects:** <[object]>; <[embed]>; <[applet]>

Required reading:

* [Can I use `plugin-types`?]
* [MDN Web Docs reference]

## Usage examples

Accepts one or more schemes or hosts, the `'self'` keyword, or the `'none'` keyword.

```formatted
plugin-types 'none'
```

```formatted
plugin-types 'self'
```

```formatted
plugin-types example.com
```

```formatted
plugin-types example.com example.org
```

```formatted
plugin-types https://*.example.com
```

```formatted
plugin-types https:
```

## Fallbacks

:x: `base-uri` **does not** fallback to `default-src`.

## Possible errors


## For developers

### ABNF ([CSP3])

```abnf
directive-name  = "plugin-types"
directive-value = serialized-source-list
```

See [[ ABNF: serialized-source-list ]]

### Type

* [source-list](https://www.w3.org/TR/CSP2/#source_list) in CSP2
* [serialized-source-list](https://www.w3.org/TR/2024/WD-CSP3-20240424/#grammardef-serialized-source-list) in CSP3

## References

* [CSP Level 2 reference]
* [CSP Level 3 reference]
* [MDN Web Docs reference]
* [Can I use `plugin-types`?]

[applet]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/applet
[Can I use `plugin-types`?]: https://caniuse.com/mdn-http_headers_content-security-policy_plugin-types
[CSP Level 2 reference]: https://www.w3.org/TR/CSP2/#directive-plugin-types
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-plugin-types
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[embed]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/embed
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/plugin-types
[npapi]: https://en.wikipedia.org/wiki/NPAPI
[object]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/object
[ppapi]: https://en.wikipedia.org/wiki/Google_Native_Client
