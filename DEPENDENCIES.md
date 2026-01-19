# Dependency Analysis Report

## Overview

This document provides an analysis of the recommended dependencies for the CSM API Toolkit, including security considerations, alternatives evaluated, and rationale for each choice.

## Current State

**Status**: New project - no legacy dependencies to audit.

The project was analyzed with the goal of establishing a minimal, secure dependency foundation for an API integration toolkit.

---

## Core Dependencies

### 1. httpx (>=0.27.0)

**Purpose**: HTTP client for API integrations

**Why httpx over alternatives**:
| Library | Pros | Cons |
|---------|------|------|
| **httpx** ✅ | Async/sync support, HTTP/2, modern API, actively maintained | Slightly newer ecosystem |
| requests | Mature, widely used | No native async, HTTP/1.1 only, larger attack surface |
| aiohttp | Good async support | Async-only, more complex API |
| urllib3 | Low-level, minimal | Too low-level for application code |

**Security considerations**:
- httpx has a smaller dependency tree than requests
- Built-in timeout defaults (prevents hanging connections)
- Supports certificate verification by default

**Transitive dependencies**: `httpcore`, `certifi`, `idna`, `sniffio`, `h11`

---

### 2. pydantic (>=2.5.0)

**Purpose**: Data validation and serialization for API request/response models

**Why pydantic**:
- Type-safe data validation catches errors early
- Automatic JSON serialization/deserialization
- Pydantic v2 has significant performance improvements (Rust core)
- Strong ecosystem for API development

**Alternatives considered**:
| Library | Verdict |
|---------|---------|
| attrs + cattrs | Good, but less API-focused |
| dataclasses | Built-in but no validation |
| marshmallow | Older, less type-safe |

**Transitive dependencies**: `pydantic-core`, `typing-extensions`, `annotated-types`

---

## Development Dependencies

### Testing
- **pytest** (>=8.0.0): Standard Python testing framework
- **pytest-asyncio** (>=0.23.0): Async test support for httpx
- **pytest-cov** (>=4.1.0): Coverage reporting

### Code Quality
- **mypy** (>=1.8.0): Static type checking
- **ruff** (>=0.2.0): Fast linter and formatter (replaces flake8, black, isort)

### Security Auditing
- **pip-audit** (>=2.7.0): Scans for known vulnerabilities (CVEs)
- **bandit** (>=1.7.0): Security-focused static analysis

---

## Dependencies Explicitly Avoided

| Library | Reason to Avoid |
|---------|-----------------|
| `requests` | Legacy HTTP client; httpx is the modern replacement |
| `aiohttp` | Adds complexity; httpx handles both sync/async |
| `python-dotenv` | Simple; stdlib `os.environ` with `.env` file loading is often sufficient |
| `click` | Only needed if building CLI; avoid until required |
| `flask/fastapi` | Only if building a server; this is a client toolkit |
| `boto3/google-cloud-*` | Add only when specific cloud integration is needed |
| `pandas` | Heavy dependency; avoid unless data analysis is core |
| `numpy` | Heavy dependency; adds significant attack surface |

---

## Security Best Practices

### 1. Pin Dependencies in Lock File
```bash
# Using pip-tools
pip-compile pyproject.toml -o requirements.lock

# Or using uv (faster)
uv pip compile pyproject.toml -o requirements.lock
```

### 2. Regular Vulnerability Scanning
```bash
# Install security tools
pip install csm-api-toolkit[security]

# Run vulnerability scan
pip-audit

# Run security linter
bandit -r src/
```

### 3. Dependency Update Strategy
- **Monthly**: Run `pip-audit` to check for CVEs
- **Quarterly**: Review and update minor versions
- **Immediately**: Patch any HIGH/CRITICAL vulnerabilities

---

## Recommended Workflow

### Installation
```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # or `.venv\Scripts\activate` on Windows

# Install with dev dependencies
pip install -e ".[all]"
```

### Running Security Checks
```bash
# Check for vulnerabilities
pip-audit

# Run security linter
bandit -r src/

# Run type checker
mypy src/

# Run linter
ruff check src/ tests/
```

---

## Dependency Tree (Minimal)

```
csm-api-toolkit
├── httpx (>=0.27.0)
│   ├── httpcore
│   ├── certifi
│   ├── idna
│   └── sniffio
└── pydantic (>=2.5.0)
    ├── pydantic-core
    ├── typing-extensions
    └── annotated-types
```

**Total production dependencies**: 2 direct, ~8 transitive

This is significantly leaner than typical API toolkits which often pull in 50+ transitive dependencies.

---

## Future Considerations

Add these only when explicitly needed:

| Feature Needed | Recommended Library |
|---------------|---------------------|
| OAuth2 authentication | `authlib` |
| Rate limiting | `limits` |
| Retry logic | Built into httpx via `httpx.AsyncClient(transport=...)` |
| Caching | `hishel` (httpx-native) or `diskcache` |
| CLI interface | `typer` (pydantic-native) |
| Configuration management | `pydantic-settings` |

---

## Conclusion

The recommended setup prioritizes:
1. **Minimal footprint**: 2 core dependencies
2. **Security**: Modern libraries with good security track records
3. **Type safety**: Full typing support for better code quality
4. **Future-proof**: Modern Python packaging (pyproject.toml, src layout)

This foundation can be extended as specific integration needs arise.
