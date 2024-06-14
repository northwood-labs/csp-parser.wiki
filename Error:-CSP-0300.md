## Overview

> [ERROR] directive `plugin-types` has an invalid value `%s` [CSP-0300]

The `plugin-types` directive allowed only _real_ media types (née mime types). The official list of media types is provided by the [IANA][iana-media-types]. While the specific _values_ are not evaluated, the type (e.g., `application`, `text`, `video`) is evaluated as one of the official types, and the sub-type (e.g., `pdf`, `plain`, `m4v`) is evaluated against a regular expression of allowable characters.

In this case, the media type(s) used for the `plugin-types` directive contains one or more of these errors. Check for misspellings or wildcard (`*`) characters.

## Directives which may trigger this error

* [[ plugin-types | Directive: plugin-types ]]

[iana-media-types]: https://www.iana.org/assignments/media-types/media-types.xhtml
