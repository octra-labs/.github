# security

report vulnerabilities privately via github security advisories (ghsa) only. never in public issues, pull requests, discussions, or by email.

- lite_node: https://github.com/octra-labs/lite_node/security/advisories/new
- webcli: https://github.com/octra-labs/webcli/security/advisories/new

include the source code, commit or release, impact, and steps to reproduce.

## terms

every submission goes through octra's automated security pipeline, which has been running since 2026-07-24 and has reviewed every public repository. every finding it has recorded is timestamped. a submission that overlaps an earlier record is not eligible for rewards. 

**only genuinely new, reachable, protocol-level findings that are likely to occur and don't require user action will be considered**. 

reviewers set severity and likelihood at their discretion, but it may be adjusted to match internal records. submissions may require a working proof of concept or a reproduction on devnet.

we aim to acknowledge serious submissions within 3 business days and to fix within 90 days. excessively generated and irrelevant reports may be ignored. we allow public disclosure only when an issue is fixed. awarded oct may be vested for up to 24 months. 

## rewards

| severity | reward |
|---|---|
| critical | up to 1,000,000 oct |
| high | up to 250,000 oct |
| medium | up to 50,000 oct |
| low | up to 5,000 oct |


## scope

`lite_node` and `webcli` only.

## rules

- devnet tests allowed with amounts less than 10 oct.
- mainnet tests NOT allowed. read only.
- no denial of service, spam or load testing.
- extortion attempts and unauthorized public disclosure forfeit any reward.
