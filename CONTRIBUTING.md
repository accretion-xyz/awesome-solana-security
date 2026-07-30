# Contributing

Thanks for helping make Awesome Solana Security useful, current, and trustworthy.

## What belongs here

A resource should be directly relevant to the security of Solana programs, clients, validators, wallets, infrastructure, cryptography, or operations. Strong additions usually have one or more of these qualities:

- primary-source documentation, research, disclosure, or postmortem;
- practical value for secure development, review, testing, or incident response;
- reproducible code, artifacts, data, or methodology;
- a public report with a clear scope and version or commit;
- a maintained tool with documented limitations; or
- a legal, intentionally vulnerable training environment.

We usually do not accept:

- generic blockchain or Rust content with no clear Solana-security application;
- thin marketing pages, lead-generation forms, or unverifiable claims;
- referral links, token promotions, or paid placement;
- duplicate entries without meaningful new material;
- scraped, copied, or AI-generated summaries that do not add primary evidence;
- undisclosed vulnerabilities in live systems; or
- exploit instructions aimed at unauthorized targets.

Commercial resources may be included when they are genuinely useful. Describe them neutrally and disclose that they are commercial or hosted when relevant.

## Before submitting

1. Check that the resource is not already listed.
2. Open the link in a private browser window and confirm it is publicly accessible.
3. Prefer a canonical permalink over a homepage or search result.
4. Read enough of the resource to write an accurate description.
5. Confirm that any security testing described was authorized or performed in a CTF/lab.

If you are publishing a live vulnerability, contact the affected team privately first. For active incidents, use an appropriate response channel such as [SEAL 911](https://securityalliance.org/seal-911).

## Entry format

Add one Markdown bullet in the most specific existing section:

```markdown
- [Resource name](https://example.com) — One neutral sentence explaining what it covers and why it is useful.
```

Use the original title and primary source. Keep the description factual; avoid superlatives, promotional claims, raw severity claims without context, and tracking parameters.

For papers, note whether the linked implementation is a research prototype. For audit reports, prefer the report library or stable report URL and make the reviewed version discoverable. For hosted tools, disclose that code or data leaves the user's environment.

## Pull request checklist

- [ ] I searched for duplicates.
- [ ] I used the primary, canonical URL.
- [ ] The link works without my authenticated session.
- [ ] The description is neutral and technically accurate.
- [ ] I disclosed commercial, hosted, archived, or experimental status where relevant.
- [ ] I placed the entry in the most specific section.
- [ ] I did not include confidential information or enable unauthorized testing.
- [ ] I ran the link checker or reviewed its result.

Small, focused pull requests are easiest to review. Maintainers may edit descriptions, move entries, decline low-signal resources, or remove abandoned and compromised links.

## Corrections and removals

Please report dead links, ownership changes, compromised domains, misleading descriptions, undisclosed conflicts, or materially outdated content. A replacement permalink is especially helpful.

Security problems in this repository itself can be reported through GitHub's private vulnerability reporting if enabled. Do not place sensitive disclosures about third-party Solana systems in a public issue.

## Style

- Use American English.
- Keep entries to one bullet and usually one sentence.
- Preserve alphabetical ordering only where a section already uses it; otherwise prefer learning order or practical importance.
- Use sentence case for descriptions.
- Do not add a new section for a single resource.
- Avoid repeating the same resource across sections unless it serves a genuinely different navigation need.

By contributing, you agree that your contribution may be redistributed under this repository's license.
