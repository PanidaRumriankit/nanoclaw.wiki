# Git Workflow Conventions

## 1. Branch Naming

**Pattern:**  
`<type>/<short-kebab-description>`

**Types:**
- `feat` – new user-facing feature
- `fix` – bug fix
- `refactor` – code change that neither fixes a bug nor adds a feature
- `perf` – performance improvement
- `chore` – tooling, deps, configs, housekeeping
- `docs` – documentation only
- `ops` – infra/DevOps/scripts
- `test` – add or improve tests
- `ci` – CI/CD pipeline changes

**Examples:**
- `feat/search-bar`
- `fix/refresh-token-expiry`
- `refactor/user-service-split`
- `ops/deploy-hook-config`
- `ci/add-project-key`

**Rules:**
- Use lowercase and kebab-case
- Description ≤ 5 words

---

## 2. Commit Messages (Conventional Commits)

**Format:**  
`<type>: <summary in imperative>`

**Examples:**
- `feat: add search bar with debounced query`
- `fix: handle expired refresh token properly`
- `refactor: extract user repository`

**Guidelines:**
- Summary ≤ 72 chars, present tense: "add", "fix", "update"

---

## 3. Pull Requests

**Title:**  
`<type>/<short-kebab-description>`

**Description:**
Implicit explanation of what this PR does

**Checklist:**
- Passing CI

**Template (`.github/pull_request_template.md`):**
```markdown
**Title:**  
Feat/Trivy-integration

**Description:**
- Add Trivy scanning step to GitHub Actions workflow for container images.
- Configure fail-on-critical and fail-on-high severity thresholds to block unsafe merges.
- Add Trivy filesystem scan targeting package.json / package-lock.json for dependency CVEs and targeting apt-get for OS vulnerabilities.

## Checklist
- [ ] CI green
```