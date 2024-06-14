## Overview

Many [directives](https://www.w3.org/TR/2024/WD-CSP3-20240613/#directives)' [value](https://www.w3.org/TR/2024/WD-CSP3-20240613/#directive-value) consist of **source lists**: [sets](https://infra.spec.whatwg.org/#ordered-set) of [strings](https://infra.spec.whatwg.org/#string) which identify content that can be fetched and potentially embedded or executed. Each [string](https://infra.spec.whatwg.org/#string) represents one of the following types of **source expression**:

1. Keywords such as ['none'](https://www.w3.org/TR/2024/WD-CSP3-20240613/#grammardef-none) and ['self'](https://www.w3.org/TR/2024/WD-CSP3-20240613/#grammardef-self) (which match nothing and the current URL’s origin, respectively)
1. Serialized URLs such as `https://example.com/path/to/file.js` (which matches a specific file) or `https://example.com/` (which matches everything on that origin)
1. Schemes such as `https:` (which matches any resource having the specified scheme)
1. Hosts such as `example.com` (which matches any resource on the host, regardless of scheme) or `*.example.com` (which matches any resource on the host’s subdomains (and any of its subdomains' subdomains, and so on))
1. Nonces such as `'nonce-ch4hvvbHDpv7xCSvXCs3BrNggHdTzxUA'` (which can match specific elements on a page)
1. Digests such as `'sha256-abcd…'` (which can match specific elements on a page)

## ABNF ([CSP3])

```abnf
serialized-source-list = ( source-expression *( required-ascii-whitespace source-expression ) ) / "'none'"
source-expression      = scheme-source / host-source / keyword-source
                         / nonce-source / hash-source

; Schemes: "https:" / "custom-scheme:" / "another.custom-scheme:"
scheme-source = scheme-part ":"

; Hosts: "example.com" / "*.example.com" / "https://*.example.com:12/path/to/file.js"
host-source = [ scheme-part "://" ] host-part [ ":" port-part ] [ path-part ]
scheme-part = scheme
              ; scheme is defined in section 3.1 of RFC 3986.
host-part   = "*" / [ "*." ] 1*host-char *( "." 1*host-char ) [ "." ]
host-char   = ALPHA / DIGIT / "-"
port-part   = 1*DIGIT / "*"
path-part   = path-absolute (but not including ";" or ",")
              ; path-absolute is defined in section 3.3 of RFC 3986.

; Keywords:
keyword-source = "'self'" / "'unsafe-inline'" / "'unsafe-eval'"
                 / "'strict-dynamic'" / "'unsafe-hashes'" /
                 / "'report-sample'" / "'unsafe-allow-redirects'"
                 / "'wasm-unsafe-eval'"

; Nonces: 'nonce-[nonce goes here]'
nonce-source  = "'nonce-" base64-value "'"
base64-value  = 1*( ALPHA / DIGIT / "+" / "/" / "-" / "_" )*2( "=" )

; Digests: 'sha256-[digest goes here]'
hash-source    = "'" hash-algorithm "-" base64-value "'"
hash-algorithm = "sha256" / "sha384" / "sha512"
```

[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240613/
