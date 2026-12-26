# My contributions

**Author:** Yash Rahangdale

This project is built on [tdavidson/portfolio](https://github.com/tdavidson/portfolio) (Apache 2.0). The base platform is not my work.

## What I added (developed with AI assistance)

- **Legal record flags:** searches US federal court and OSHA records by company name, for a person to confirm or reject. Code: `lib/diligence/legal/`, `components/diligence/legal-flags-panel.tsx`, `app/api/diligence/[id]/legal-flags/`.
- A database migration with row-level access rules for the flags.
- Name-matching tests.
- A fix for a test that failed on Windows path separators.

## Status and limits

- Unit tests pass. Live court and OSHA results are not yet verified.
- US sources only. A match is a lead to check, and no match does not mean a clean record.
