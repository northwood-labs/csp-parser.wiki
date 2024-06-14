## Overview

The `report-to` directive instructs the user agent to report attempts to violate the Content Security Policy. These violation reports consist of JSON documents sent via an HTTP POST request to the specified URI.

> [!WARNING]
> In [CSP Level 3][CSP3], the [[ report-uri | Directive: report-uri ]] directive is deprecated in favor or `report-to` which has a _different syntax_. Not all browsers support `report-to` yet, so we recommend using BOTH until browser support for `report-to` improves.

Required reading:

* [Can I use `report-to`?]
* [Reporting-Endpoints]
* [MDN Web Docs reference]

## Usage examples

> [!IMPORTANT]
> MUST be used alongside the [[ Reporting-Endpoints | Header: Reporting-Endpoints ]] header.

```formatted
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
```

```formatted
report-to csp-endpoint
```

## Fallbacks

:white_check_mark: `report-to` will fallback to `report-uri` if it is undefined.

* [[ report-uri | Directive: report-uri ]]
  * [[ report-to | Directive: report-to ]]

## Possible errors

**This evaluates both the `Reporting-Endpoints` header alongside the `report-to` directive.**

* [[ CSP-0501 | Error: CSP-0501 ]] — [ERROR] directive `report-to` may only have a single value

Although the `report-uri` directive accepted multiple endpoints, the `report-to` directive may only reference a single identifier from the `Reporting-Endpoints` header. If there is more than one, then this error will occur.

* [[ CSP-0502 | Error: CSP-0502 ]] — [ERROR] directive `%s` refers to undefined reporting endpoint `%s`

The `report-to` directive MUST reference an identifier from the `Reporting-Endpoints` header. If the name was misspelled, or was a URL instead of a name, this error will occur.

* [[ CSP-0510 | Error: CSP-0510 ]] — [ERROR] token-pair `%s` does not contain an `=` character

The `Reporting-Endpoints` header SHOULD return one or more `{endpoint-name}="{URL}"` pairs. This error means that there was a response value that was not a pairing with `=` as a delimiter.

* [[ CSP-0511 | Error: CSP-0511 ]] — [ERROR] `%s` appears to be missing a comma between token-pairs

* [[ CSP-0512 | Error: CSP-0512 ]] — [ERROR] token-pair `%s` is missing either a key or value

This means that either the left or right side of the `=` sign is empty. There will be an additional error message containing more specific information.

* [[ CSP-0513 | Error: CSP-0513 ]] — [ERROR] token-pair `%s` is missing a key

As clarification of the previous error, this means that the key/name (left) side of the `=` symbol is blank.

* [[ CSP-0514 | Error: CSP-0514 ]] — [ERROR] token-pair `%s` has a key with invalid characters

This means that the key/name (left) side of the `=` symbol contains characters that are disallowed. Valid token characters are documented in [RFC 9110] § 5.6.2.

* [[ CSP-0515 | Error: CSP-0515 ]] — [ERROR] token-pair `%s` is missing a URL

As clarification of the previous error, this means that the URL (right) side of the `=` symbol is blank.

* [[ CSP-0516 | Error: CSP-0516 ]] — [ERROR] token-pair `%s` URL is not enclosed in double quotes

The `Reporting-Endpoints` header SHOULD return one or more `{endpoint-name}="{URL}"` pairs. This error means that the URL is not wrapped in double-quotes.

* [[ CSP-0517 | Error: CSP-0517 ]] — [ERROR] token-pair `%s` URL is not a valid URL

We use a [URL parser] which aligns with the [WHATWG URL Living Standard] ([2023-05-24 snapshot](https://url.spec.whatwg.org/commit-snapshots/eee49fdf4f99d59f717cbeb0bce29fda930196d4/)). We use this to validate that the URL is, in fact, a URL. If not, this error will be returned.

This URL is also not permitted to contain a URL _fragment_, and if it does, it will fail validation and return this error.

## For developers

### ABNF ([CSP3])

```abnf
directive-name  = "report-to"
directive-value = token
```

See [RFC 9110] § 5.6.2

### Type

* [token](https://datatracker.ietf.org/doc/html/rfc9110#section-5.6.2) in [RFC 9110] § 5.6.2

## References

* [CSP Level 3 reference]
* [Can I use `report-to`?]
* [MDN Web Docs reference]
* [Reporting-Endpoints]

[Can I use `report-to`?]: https://caniuse.com/mdn-http_headers_content-security-policy_report-to
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-report-to
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/report-to
[Reporting-Endpoints]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Reporting-Endpoints
[RFC 9110]: https://datatracker.ietf.org/doc/html/rfc9110#section-5.6.2
[URL parser]: https://github.com/nlnwa/whatwg-url
[WHATWG URL Living Standard]: https://url.spec.whatwg.org
