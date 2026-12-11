# 06 Lens: Security and trust boundaries

**Question:** Who can do what, and where does the system trust something it should not?
**Run when** the system takes outside input or holds user data.
**Output:** findings with ids `SE-n`, in the format of `references/finding-format.md`.

This is a design-level review of the code, not a penetration test. Unless the code itself proves it, label findings `Potential Risk`.

## Method

1. From the map, list every entry point (routes, queues, files, CLI args) and every internal service call.
2. For each entry point, find where authentication and authorization happen. Note the ones with none.
3. Follow each piece of outside input to where it is used.

## What to look for

- **Missing authorization:** a route that checks who you are but not what you may do, or checks nothing.
- **Tenant isolation:** can one customer's request reach another customer's data (an id from the request used without an ownership check; a namespace or tenant taken from the request body instead of the verified identity)?
- **Trust boundaries:** an internal API or header trusted because "only our service calls it", with no check.
- **Injection and unsafe input:** string-built SQL, shell commands, file paths from users, unsafe deserialization, template injection.
- **Secrets:** keys or passwords in code, config checked in, or written to logs. Cite file and line only; never copy the value.
- **Sensitive data exposure:** personal data in logs, error messages, URLs, or stored without need.
- **File handling:** uploads without type or size limits, path traversal.
- **Excess permissions:** broad service accounts, wildcard access.
- **Auditability:** security-relevant actions that leave no record.
- **Token handling:** tokens in URLs, no expiry or revocation path, cached longer than allowed.

## Finding hints

- What happens: say what the attacker or wrong user controls, and what they reach.
- Fix: the specific check or boundary to add, and where.

**Done when:** every entry point in the map has been classified (protected / unprotected / not applicable), and every citation was re-checked against the code.
**Do not:** print secret values. Do not report generic hardening advice with no code behind it.
