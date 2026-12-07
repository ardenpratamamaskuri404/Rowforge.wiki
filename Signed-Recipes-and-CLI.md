# Signed Recipes (`.rfr`) & CLI Reference

Rowforge serializes a canonical AST + SHA-256 digest signed with **Ed25519** (asymmetric public/secret keys) or **HMAC-SHA256** (shared symmetric key). Any tampering triggers pre-execution rejection.

## Essential CLI Commands

```bash
# Validate policy and inspect files
rowforge validate-policy policy.toml
rowforge inspect input/staff.csv --policy policy.toml

# Validate & preview without writing output files
rowforge validate 'from "staff.csv" where city = "Jakarta" save to "jkt.xlsx"' --policy policy.toml --lang en
rowforge dry-run  'from "staff.csv" where city = "Jakarta" save to "jkt.xlsx"' --policy policy.toml --lang en

# Execute directly & append to hash-chained audit.log
rowforge run 'from "staff.csv" where city = "Jakarta" save to "jkt.xlsx"' --policy policy.toml --audit-log audit.log

# Recipe keygen -> save -> verify -> run
rowforge recipe keygen --algorithm ed25519
rowforge recipe save monthly_jkt 'from "staff.csv" where city = "Jakarta" save to "jkt.xlsx"' monthly_jkt.rfr --policy policy.toml --key <secret_hex>
rowforge recipe verify monthly_jkt.rfr --policy policy.toml --key <public_hex>
rowforge recipe run monthly_jkt.rfr --policy policy.toml --key <public_hex> --audit-log audit.log

# Audit log integrity check
rowforge audit verify audit.log
```
