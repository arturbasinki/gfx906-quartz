XGrammar v0.2.9 (commit 8f9a127), vendored unchanged: `include/` and `cpp/`
without the TVM FFI bindings, plus the two header-only libraries it uses
(`third_party/picojson`, and dlpack at bbd2f4d). quartz/core/schema.cpp is its
only user.

Source: https://github.com/mlc-ai/xgrammar (Apache-2.0, see LICENSE and NOTICE).

The Makefile builds it with XGRAMMAR_LOG_CUSTOMIZE=1: schema.cpp receives the
converter's warnings about constraints it ignores, and refuses such a schema.
