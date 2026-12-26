# 0.10.0

* Use oo-bindgen 0.9.
* RFC 3339 timestamps are formatted by `tracing-subscriber` itself, so a crate that includes the implementation no longer needs its `chrono` feature.
* Correct the documentation of the `system` time format: it's the same as `rfc_3339`, and is kept for compatibility.
