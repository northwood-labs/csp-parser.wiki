## Overview

The `Reporting-Endpoints` HTTP response header allows website administrators to specify one or more endpoints that are used to receive errors such as CSP violation reports, [Cross-Origin-Opener-Policy] reports, or other generic violations.

This header can be used in combination with the [[ Content-Security-Policy | Header: Content-Security-Policy ]] header [[ report-to | Directive: report-to ]] directive. For more details on setting up CSP reporting, see the Content Security Policy (CSP) documentation.

## Usage

```formatted
Reporting-Endpoints: <name>="<endpoint>"
Reporting-Endpoints: <name>="<endpoint>", <name>="<endpoint>"
```

```formatted
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports",
                     hpkp-endpoint="https://example.com/hpkp-reports"
```

## References

* [MDN Web Docs reference]
* [Reporting API]

[Cross-Origin-Opener-Policy]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Opener-Policy
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Reporting-Endpoints
[Reporting API]: https://w3c.github.io/reporting/
