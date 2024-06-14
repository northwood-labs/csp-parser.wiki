## Overview

The `sandbox` directive enables a sandbox for the requested resource similar to the <[iframe sandbox]> attribute.

It applies restrictions to a page's actions including preventing popups, preventing the execution of plugins and scripts, and enforcing a `same-origin` policy.

Required reading:

* [Can I use `sandbox`?]
* [MDN Web Docs reference]

## Usage examples

The [HTML Living Specification] is always in a state of flux (by design). Because of this, this library supports the <[iframe sandbox]> values that are documented in the [MDN reference][iframe sandbox].

<dl>
  <dt id="allow-downloads"><code>allow-downloads</code></dt>
  <dd><p>Allows downloading files through an <a href="https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a"><code>&lt;a&gt;</code></a> or <a href="https://developer.mozilla.org/en-US/docs/Web/HTML/Element/area"><code>&lt;area&gt;</code></a> element with the <a href="https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a#download">download</a> attribute, as well as through the navigation that leads to a download of a file. This works regardless of whether the user clicked on the link, or JS code initiated it without user interaction.</p></dd>

  <dt id="allow-forms"><code>allow-forms</code></dt>
  <dd><p>Allows the page to submit forms. If this keyword is not used, form will be displayed as normal, but submitting it will not trigger input validation, sending data to a web server or closing a dialog.</p></dd>

  <dt id="allow-modals"><code>allow-modals</code></dt>
  <dd><p>Allows the page to open modal windows by <a href="https://developer.mozilla.org/en-US/docs/Web/API/Window/alert"><code>Window.alert()</code></a>, <a href="https://developer.mozilla.org/en-US/docs/Web/API/Window/confirm"><code>Window.confirm()</code></a>, <a href="https://developer.mozilla.org/en-US/docs/Web/API/Window/print"><code>Window.print()</code></a> and <a href="https://developer.mozilla.org/en-US/docs/Web/API/Window/prompt"><code>Window.prompt()</code></a>, while opening a <a href="https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog"><code>&lt;dialog&gt;</code></a> is allowed regardless of this keyword. It also allows the page to receive <a href="https://developer.mozilla.org/en-US/docs/Web/API/BeforeUnloadEvent"><code>BeforeUnloadEvent</code></a> event.</p></dd>

  <dt id="allow-orientation-lock"><code>allow-orientation-lock</code></dt>
  <dd><p>Lets the resource <a href="https://developer.mozilla.org/en-US/docs/Web/API/Screen/lockOrientation">lock the screen orientation</a>.</p></dd>

  <dt id="allow-pointer-lock"><code>allow-pointer-lock</code></dt>
  <dd><p>Allows the page to use the <a href="https://developer.mozilla.org/en-US/docs/Web/API/Pointer_Lock_API">Pointer Lock API</a>.</p></dd>

  <dt id="allow-popups"><code>allow-popups</code></dt>
  <dd><p>Allows popups (like from <a href="https://developer.mozilla.org/en-US/docs/Web/API/Window/open"><code>Window.open()</code></a>, <code>target="_blank"</code>, <a href="https://developer.mozilla.org/en-US/docs/Web/API/Window/showModalDialog"><code>Window.showModalDialog()</code></a>). If this keyword is not used, that functionality will silently fail.</p></dd>

  <dt id="allow-popups-to-escape-sandbox"><code>allow-popups-to-escape-sandbox</code></dt>
  <dd><p>Allows a sandboxed document to open a new browsing context without forcing the sandboxing flags upon it. This will allow, for example, a third-party advertisement to be safely sandboxed without forcing the same restrictions upon the page the ad links to. If this flag is not included, a redirected page, popup window, or new tab will be subject to the same sandbox restrictions as the originating <code>&lt;iframe&gt;</code>.</p></dd>

  <dt id="allow-presentation"><code>allow-presentation</code></dt>
  <dd><p>Allows embedders to have control over whether an iframe can start a <a href="https://developer.mozilla.org/en-US/docs/Web/API/PresentationRequest">presentation session</a>.</p></dd>

  <dt id="allow-same-origin"><code>allow-same-origin</code></dt>
  <dd><p>If this token is not used, the resource is treated as being from a special origin that always fails the <a href="https://developer.mozilla.org/en-US/docs/Glossary/Same-origin_policy">same-origin policy</a> (potentially preventing access to <a href="https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy#cross-origin_data_storage_access">data storage/cookies</a> and some JavaScript APIs).</p></dd>

  <dt id="allow-scripts"><code>allow-scripts</code></dt>
  <dd><p>Allows the page to run scripts (but not create pop-up windows). If this keyword is not used, this operation is not allowed.</p></dd>

  <dt id="allow-top-navigation"><code>allow-top-navigation</code></dt>
  <dd><p>Lets the resource navigate the top-level browsing context (the one named <code>_top</code>).</p></dd>

  <dt id="allow-top-navigation-by-user-activation"><code>allow-top-navigation-by-user-activation</code></dt>
  <dd><p>Lets the resource navigate the top-level browsing context, but only if initiated by a user gesture.</p></dd>

  <dt id="allow-top-navigation-to-custom-protocols"><code>allow-top-navigation-to-custom-protocols</code></dt>
  <dd><p>Allows navigations to non-<code>http</code> protocols built into browser or <a href="https://developer.mozilla.org/en-US/docs/Web/API/Navigator/registerProtocolHandler/Web-based_protocol_handlers">registered by a website</a>. This feature is also activated by <code>allow-popups</code> or <code>allow-top-navigation</code> keyword.</p></dd>
</dl>

## Fallbacks

:x: `sandbox` **does not** fallback to `default-src`.

## Possible errors

* [[ CSP-0700 | Error: CSP-0700 ]] — [ERROR] directive `%s` has an invalid value `%s`

## For developers

### ABNF ([CSP3])

```abnf
directive-name  = "sandbox"
directive-value = "" / token *( required-ascii-whitespace token )
```

See [RFC 9110] § 5.6.2

### Type

* [token](https://datatracker.ietf.org/doc/html/rfc9110#section-5.6.2) in [RFC 9110] § 5.6.2

## References

* [CSP Level 2 reference]
* [CSP Level 3 reference]
* [MDN Web Docs reference]
* [Can I use `sandbox`?]

[Can I use `sandbox`?]: https://caniuse.com/mdn-http_headers_content-security-policy_sandbox
[CSP Level 2 reference]: https://www.w3.org/TR/CSP2/#directive-sandbox
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240613/#directive-sandbox
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240613/
[HTML Living Specification]: https://html.spec.whatwg.org/multipage/
[iframe sandbox]: https://developer.mozilla.orghttps://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe#sandbox
[MDN Web Docs reference]: https://developer.mozilla.orghttps://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/sandbox
[RFC 9110]: https://datatracker.ietf.org/doc/html/rfc9110#section-5.6.2
