# Definition of Done 
A story is done only when every item is checked:

- [ ] Acceptance criteria met and demoed
- [ ] Unit tests, plus integration tests where it touches the database or another service
- [ ] CI green: build, tests, CodeQL, gitleaks, Trivy
- [ ] Security checked against the OWASP ASVS Level 1 checklist. No secrets or real PII in code, logs or test data
- [ ] Logs and traces for the new paths
- [ ] README or decision record updated if anything changed
- [ ] Merged through a pull request, reviewed by Claude 