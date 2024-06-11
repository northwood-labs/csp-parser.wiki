## Overview

The `Content-Security-Policy` HTTP response header  allows website administrators to control resources the user agent is allowed to load for a given page. It will _enforce_ the policy, and send reports back to the URLs defined with the [[ report-uri | Directive: report-uri ]] or [[ report-to | Directive: report-to ]] directives. This helps guard against cross-site scripting attacks ([Cross-site scripting]).

See [Content Security Policy (CSP)] for more information.

## References

* [CSP Level 2 reference]
* [CSP Level 3 reference]
* [MDN Web Docs reference]

[Content Security Policy (CSP)]: https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP
[Cross-site scripting]: https://developer.mozilla.org/en-US/docs/Glossary/Cross-site_scripting
[CSP Level 2 reference]: https://www.w3.org/TR/CSP2/
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy
