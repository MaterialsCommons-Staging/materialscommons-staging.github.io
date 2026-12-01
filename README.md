# materialscommons-staging.github.io

Organisation site of MaterialsCommons-Staging. It holds only discovery documents for the
[Materials Commons Tier 0](https://materialscommons-staging.github.io/mc-dsp-tiers/) demo
[mc-tier0-demo-battery-kb](https://github.com/MaterialsCommons-Staging/mc-tier0-demo-battery-kb).

Project sites are served under `/<repo>/`. RFC 8615 well-known URIs must sit at the root of
the origin, and on `materialscommons-staging.github.io` only this repository can publish there.

| File | URL | Form tested |
|---|---|---|
| `.well-known/mc-dcat-ap.json` | https://materialscommons-staging.github.io/.well-known/mc-dcat-ap.json | Origin-level document with a `.json` suffix, so Pages serves `application/json` |
| `.well-known/mc-dcat-ap/mc-tier0-demo-battery-kb` | https://materialscommons-staging.github.io/.well-known/mc-dcat-ap/mc-tier0-demo-battery-kb | Path-suffix form after RFC 8414 Section 3.1 and RFC 9728 Section 3.1 |

Both files have the same content: the `discovery.json` written by `generate.py` in the demo
repository. Copy it here after regenerating.

The origin-level form of the current profile text, `/.well-known/mc-dcat-ap` without suffix,
is not published. On static hosting a path cannot be a file and a directory at the same time,
so it cannot coexist with the path-suffix form.

`.nojekyll` keeps `.well-known/` in the published site.

Content: CC BY 4.0.
