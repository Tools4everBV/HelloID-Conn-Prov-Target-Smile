# Change Log

All notable changes to this project will be documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com), and this project adheres to [Semantic Versioning](https://semver.org).

## [2.0.0] - 2026-11-18

### Added

- Added resource creation functionality for departments (resources/departments/resources.ps1)
- Added resource creation functionality for titles (resources/titles/resources.ps1)
- Added JSON body examples for account, department, and title resources (assets/)
- Added GitHub workflow for automated release creation (.github/workflows/createRelease.yaml)
- Added GitHub workflow for changelog verification (.github/workflows/verifyChangelog.yaml)
- Added resource creation with its own optional webhook key per resource type (DepartmentWebhookGUID and TitleWebhookGUID); enter the WebhookGUID value when one webhook is used
- Added the database ID that Smile returns to the audit logs of all actions (information only, not stored and not used as AccountReference)
- Added standard field mapping file (fieldMapping.json) with commonly used fields
- Added comprehensive setup documentation in README including Smile configuration steps
- Added development resources section with API endpoint documentation
- Added detailed remarks about EmployeeNumber handling, delete action behavior, and testing procedures

### Changed

- **Breaking:** the JSON fields sent to Smile are renamed from Dutch to English. Existing implementations must update the import template in Smile together with the connector (see `assets/accountJsonBodyExample.json`), not only re-import `fieldMapping.json`:
  - `Nummer` is now `EmployeeNumber`
  - `Voornaam` is now `FirstName`
  - `Achternaam` is now `LastName`
  - `Tussenvoegsel` is no longer sent separately; the prefix is part of `LastName`
  - `Team` is now `Department`
- **Breaking:** the field mapping changed, so re-import `fieldMapping.json` and review it per implementation: `Title` is added (Title.ExternalId, the job title code), `EmployeeNumber` is mapped for Create only, and `Email` and `Username` use the placeholder Person.Accounts.MicrosoftActiveDirectory (adjust to the customer's Active Directory target system)
- **Breaking:** create now sends `Active` as `false`, so an existing active account in Smile becomes inactive until the enable action runs (see Create behavior in the README)
- Changed disable and enable actions to only set Active (false/true), in line with the updated Smile webhook JSON
- Changed delete to also set Active to false (in case the account was still active), in addition to emptying Email and Username
- TenantGUID is now optional; the tenant part is left out of the webhook URL when it is empty
- Changed update, enable, disable and delete to add the EmployeeNumber to the request body only instead of to `Data`, so HelloID no longer filters values that are not in the field mapping
- Changed update to leave `PreviousData` empty, so HelloID no longer reports "no changes" while the update was executed (the current data cannot be retrieved)
- Simplified Resolve-SmileError, because the webhook returns no error details
- Restructured the README to the current Tools4ever connector layout (warning block, feature legend, remarks per webhook limitation and action, script conventions) and clarified the connection settings in README.md and configuration.json
- Shortened the script header notes and moved the Smile webhook explanation to the README
- Refactored all lifecycle scripts (create.ps1, update.ps1, enable.ps1, disable.ps1, delete.ps1) with improved error handling and logging
- Enhanced update.ps1 to automatically add EmployeeNumber from AccountReference to prevent duplicates when source EmployeeNumber changes
- Updated fieldMapping.json to include new fields and ensure proper mapping for account attributes
- Enhanced LastName field mapping to use complex JavaScript logic supporting multiple naming conventions (B, BP, P, PB) with partner name combinations
- Completely rewrote README.md with extensive documentation including:
  - Supported features overview with detailed feature matrix
  - Step-by-step setup guide for Smile configuration
  - Expanded connection settings documentation
  - Detailed correlation configuration explanation
  - Field mapping guidance with fixed value field examples
  - Enhanced remarks section with comprehensive explanations
- Improved error handling across all scripts for better troubleshooting
- Updated logo reference to use GitHub raw URL

### Removed

- **Breaking:** removed the `Telefoonnummer` field from the field mapping, as Smile no longer uses it

### Fixed

- Fixed EmployeeNumber handling in update script to prevent duplicate account creation when EmployeeNumber changes in source system
- Improved logging consistency across all lifecycle actions

## [1.0.0] - 2024-04-03

This is the first official release of _HelloID-Conn-Prov-Target-Smile_. This release is based on template version _1.0.1_.

### Added

- Initial release with basic lifecycle actions (create, update, enable, disable, delete)
- Basic field mapping configuration
- Connection settings for Smile webhook API
- Basic README documentation
