# Security policy

NobleOS is pre-release software. Don't use it where security matters yet. We still want to hear about every vulnerability: fixing them now is how it becomes safe to use later.

## Reporting a vulnerability

**Don't open a public issue.** Report it privately through GitHub:

1. Open the affected repository (`nobleos`, `nobleos-kernel`, `nobleos-sdk` or `nobleos-wine`). If you aren't sure which one, use `nobleos`.
2. Go to **Security → Report a vulnerability**.

Please include:
- the component and the commit or build you tested;
- what an attacker gains (for example: user to kernel, one user to another, reading another process's memory, denial of service);
- steps to reproduce, ideally a proof of concept;
- whether the same input on Windows behaves differently.

You don't need a polished report. A crash log and a reproducer are enough.

## What happens next

| Step | Target |
|---|---|
| We acknowledge your report | within 3 business days |
| We confirm or reject it and give it a severity | within 10 business days |
| Fix for critical and high severity | within 30 days of confirmation |
| Fix for medium and low severity | within 90 days of confirmation |

We'll keep you updated in the advisory as we go. Every fix ships with a regression test, and with a fuzzer when the bug is in a parser.

## Disclosure

We follow coordinated disclosure. We publish a GitHub security advisory when the fix is released, or 90 days after your report, whichever comes first, unless we agree a different date with you. We credit you in the advisory unless you ask us not to.

## Scope

In scope: code in the NobleOS repositories.

These security boundaries are in scope:
- user mode to kernel mode;
- one user to another;
- a lower integrity level to a higher one;
- a remote attacker to anything on the machine.

An administrator getting into the kernel is out of scope for now, because NobleOS doesn't enforce driver signing yet.

Code from other projects:
- **Wine-derived code** (`nobleos-wine`): report it to us. If the bug is also in upstream Wine, we coordinate with the Wine project.
- **Other third-party code** (ACPICA, FreeType, Mesa, ...): report it to us. We'll coordinate with the upstream project.

Out of scope: bugs that need physical access to an unlocked machine, social engineering, and findings from automated scanners with no demonstrated impact.

## Safe harbour

We won't take legal action over good-faith research that follows this policy:
- test only on systems you own;
- don't access other people's data;
- give us reasonable time to fix the issue before you disclose it.
