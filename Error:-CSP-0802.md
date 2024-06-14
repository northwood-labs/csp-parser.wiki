## Overview

> [ERROR] directive `child-src` is deprecated; use `frame-src` and/or `worker-src` instead [CSP-0802]

If `child-src` is part of the CSP policy, this warning will be returned _no matter what_.

Usage of `child-src` should be replaced with `frame-src` for <[frame]> and <[iframe]>, and `worker-src` for usage of [Web Workers].

## Directives which may trigger this error

* [[ child-src | Directive: child-src ]]

[frame]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/frame
[iframe]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe
[Web Workers]: https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers
