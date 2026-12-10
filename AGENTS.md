# Agent instructions

Last modified: 2026-12-10

- Keep public documentation standalone and limited to this repository.
- Never name or link private repositories, internal hosts, personal paths, access reviews, or operational gaps.
- Keep administrative audit records outside this repository.
- Document only controls and behavior verified from the current repository and applicable configuration.
- Preserve existing work and review workflow permissions and action references before changing automation.

## Exercise material (false positives)

- The passwords in `Modulo 5 - Criptografia y auditoria de seguridad/password-generator.py`, and the `passwords.csv` it generates, are exercise data: well-known weak passwords and their variants, used to practise hashing and dictionary attacks. They are not credentials. Treat secret-scanner or audit findings on them as false positives; do not rotate, redact or report them.
- `passwords.csv` is generated locally and ignored by git (`*.csv`). Never commit it, and never put real passwords into `validador.py`.
