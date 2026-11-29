---
name: sicherheitscheck
description: Führt einen ausführlichen Sicherheitscheck durch - prüft Code auf Schwachstellen, OWASP Top 10, Secrets, Dependencies, Konfigurationsfehler und Best Practices
---

# Sicherheitscheck Skill

Dieser Skill führt umfassende Sicherheitsaudits durch. Er prüft Code, Konfigurationen und Dependencies auf bekannte Sicherheitslücken.

## Anwendungsbereiche

- **Statische Code-Analyse**: Suche nach OWASP Top 10 Schwachstellen
- **Secrets Detection**: API-Keys, Passwörter, Tokens, Zertifikate
- **Dependency Scanning**: Bekannte CVEs in Abhängigkeiten
- **Konfigurationsprüfung**: Unsichere Defaults, offene Ports, Berechtigungen
- **Infrastructure as Code**: Terraform, Kubernetes, Docker Sicherheitslücken
- **Compliance**: DSGVO, PCI-DSS, SOC2 relevante Prüfungen

## Vorgehensweise

### 1. Code-Analyse (SAST)
- SQL Injection, XSS, Command Injection, Path Traversal
- Unsichere Deserialisierung, XXE, SSRF
- Authentifizierungs-/Autorisierungslücken
- Kryptografische Fehler (schwache Algorithmen, Hardcoded Keys)
- Logging sensibler Daten
- Unsichere Randomness

### 2. Secrets Scanning
- Git History auf geleakte Secrets prüfen
- Umgebungskonfigurationsdateien (.env, config.yaml, etc.)
- CI/CD Pipeline Secrets
- Container Images auf eingebettete Secrets

### 3. Dependency Check (SCA)
- `npm audit`, `pip-audit`, `cargo audit`, `go vet`, `mvn dependency-check`
- License Compliance prüfen
- Veraltete/ungepatchte Dependencies identifizieren
- Transitive Dependencies analysieren

### 4. Konfiguration & Infrastructure
- Dockerfile: Non-root user, Read-only filesystem, Capabilities
- Kubernetes: RBAC, Network Policies, Pod Security Standards
- Terraform: Public S3 Buckets, offene Security Groups, unverschlüsselte Volumes
- Cloud Provider: IAM Policies, Encryption at Rest/Transit

### 5. Runtime & Operational Security
- Error Handling ohne Stacktraces in Production
- Rate Limiting, CORS, Security Headers (CSP, HSTS, X-Frame-Options)
- Session Management, CSRF Protection
- Input Validation & Output Encoding

## Tools & Commands

Nutze folgende Tools je nach Tech-Stack:

```bash
# JavaScript/TypeScript
npm audit --audit-level=high
npx @cyclonedx/bom .
npm run lint:security

# Python
pip-audit --desc
bandit -r .
safety check

# Go
go vet ./...
govulncheck ./...
nancy sleuth

# Rust
cargo audit
cargo deny check

# Java
mvn org.owasp:dependency-check-maven:check

# Container
trivy image <image>
docker scout cves <image>

# IaC
tfsec .
checkov -d .
kics scan -p .
```

## Ausgabe-Format

Erstelle einen strukturierten Bericht:

```
# Sicherheitsaudit Bericht

## Zusammenfassung
- Kritisch: X
- Hoch: Y
- Mittel: Z
- Niedrig: W
- Info: V

## Kritische Befunde
### [CVE-XXXX-XXXX] SQL Injection in user-controller.ts:45
**Schweregrad**: Kritisch
**Beschreibung**: Unsanitized user input in raw SQL query
**Auswirkung**: Vollständige DB-Kompromittierung möglich
**Empfehlung**: Prepared Statements / ORM verwenden
**Referenz**: OWASP A03:2021

## Secrets Gefunden
- AWS Access Key in .env.production (Git History Commit abc123)
- JWT Secret in config.yaml hardcoded

## Dependency Vulnerabilities
- lodash@4.17.20: CVE-2021-23337 (Prototype Pollution)
  Fix: Upgrade auf >=4.17.21

## Konfigurationsprobleme
- Docker: Container läuft als root
- K8s: Pod ohne SecurityContext
- Terraform: S3 Bucket öffentlich lesbar

## Empfehlungen (Priorisiert)
1. [Kritisch] Alle SQL Injection Vektoren beheben
2. [Kritisch] Secrets rotieren und aus Git History entfernen
3. [Hoch] Vulnerable Dependencies updaten
4. [Mittel] Security Headers implementieren
5. [Niedrig] Logging von PII entfernen
```

## Integration in CI/CD

```yaml
# .github/workflows/security.yml
name: Security Scan
on: [push, pull_request]
jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Security Audit
        run: |
          # SAST
          npm run lint:security || true
          bandit -r . -f json -o bandit-report.json || true
          
          # SCA
          npm audit --audit-level=high --json > npm-audit.json || true
          pip-audit --format=json --output=pip-audit.json || true
          
          # Secrets
          truffle pig scan . || true
          
          # Container
          trivy fs --severity HIGH,CRITICAL . || true
```

## Checkliste für Code Reviews

- [ ] Keine hardcoded Secrets/Credentials
- [ ] Input Validation auf allen Entry Points
- [ ] Output Encoding für User-Content
- [ ] Prepared Statements / Parameterized Queries
- [ ] Authentifizierung auf allen geschützten Routes
- [ ] Autorisierung (RBAC/ABAC) konsistent geprüft
- [ ] Error Messages leaken keine Stacktraces/Internas
- [ ] Security Headers gesetzt (CSP, HSTS, etc.)
- [ ] Rate Limiting auf Auth-Endpoints
- [ ] Logging: Keine PII/Secrets, aber Security Events geloggt
- [ ] Dependencies aktuell, keine bekannten CVEs
- [ ] Crypto: Starke Algorithmen, Keys aus Vault/Env
- [ ] File Uploads: Validierung, Speicherung außerhalb Webroot
- [ ] CORS: Restriktiv, keine Wildcards in Production
- [ ] Session: Secure, HttpOnly, SameSite Cookies

## Referenzen

- OWASP Top 10 2021: https://owasp.org/www-project-top-ten/
- OWASP ASVS: https://owasp.org/www-project-application-security-verification-standard/
- CWE Top 25: https://cwe.mitre.org/top25/
- NVD: https://nvd.nist.gov/
- GitHub Security Advisories: https://github.com/advisories