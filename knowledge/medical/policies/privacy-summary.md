# Privacy in short

Reviewed 2026-12-25. The full text is in [privacy and data](https://github.com/Zahidulislam2222/mediconnect-infrastructure-production/blob/main/docs/PRIVACY-AND-DATA.md). Accounts are by invitation and hold synthetic test data; do not enter real health data.

| Question | Answer |
|---|---|
| Which data? | Account, visits, records, messages, payments without card numbers, questions to the assistant |
| Where? | Records of US accounts are stored in the US, records of EU accounts in the EU. Some outside companies, such as the payment and the model company, are not fixed to a region |
| Who sees it? | You and doctors with a care relationship; opening a record is written down |
| How protected? | Encrypted connection and storage, names, contact data and messages encrypted a second time, second factor at sign-in |
| Can I get a copy? | Yes, in Settings, as a FHIR file |
| Can I delete it? | You can ask in Settings; a person reviews it, and some records may have to be kept |
| What does the assistant get? | Your text after recognised personal details are removed. Removal can miss something, so leave such details out. It is a program, not a person, and gives no diagnosis |
| How long? | Assistant conversations end after 90 days; other periods are in the [data retention](https://github.com/Zahidulislam2222/mediconnect-infrastructure-production/blob/main/compliance/data-retention-policy.md) page |
| Outside companies? | Listed in [vendors and agreements](https://github.com/Zahidulislam2222/mediconnect-infrastructure-production/blob/main/compliance/baa-readiness.md). No agreement for real health data has been signed yet |
