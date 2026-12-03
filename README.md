# 18 — Insider Cluster Buy Radar

Cited Form 4 purchase clusters with explicit disclosure and amendment handling.

Documented local v0.1 scope, Python 3.12/3.13. [Specification](docs/SPECIFICATION.md) · [Acceptance criteria](docs/ACCEPTANCE.md) · [Security](SECURITY.md) · [Test evidence](docs/TEST_REPORT.md).

```sh
uv sync --locked
uv run insider-cluster-buy-radar run --file examples/request.json
uv run pytest -q --cov=platform_insiders --cov-fail-under=90
uv run python scripts/smoke.py
uv run python scripts/benchmark.py
uv build
```

Disclosure examples write only to private local state. Use the component root environment variable described in the specification to select an isolated directory.

All bundled examples and annotations are synthetic and original. Tests assess the stated software contract; they do not establish financial prediction or human stress validity. See the specification for supported formats and deferred capabilities.

## Owner and license

MIT © Dhruv Pratap Singh. [GitHub](https://github.com/iamdpsingh) · [LinkedIn](https://in.linkedin.com/in/dhruvpratapsingh30) · [Portfolio](https://iamdpsingh.vercel.app/). [License](LICENSE). Shared scope/progress is kept in the owner's private financial-platform-context repository. Dependencies retain their own licenses.
