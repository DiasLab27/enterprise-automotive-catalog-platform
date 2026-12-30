# Security Review

## Assessment

Catalogue data is less sensitive than health or insurance data, but three assets matter: supplier commercial terms, integrity of safety-related fitment, and access to the operational database.

## Threats

| STRIDE | Scenario | Control | Residual |
|---|---|---|---|
| Spoofing | Someone uploads as a supplier | Separate role and prefix, short-lived access, checksum | Low |
| Tampering | A rule is changed to make a wrong part valid | Reference cases, approval of safety changes, history | Medium |
| Repudiation | Nobody knows who approved a release | Named approval in the manifest | Low |
| Information disclosure | Partner sees another partner's prices | Files and signed access per partner; prices outside common files | Medium |
| Denial of service | Extraction saturates MongoDB | Secondary, connection limit, automatic stop | Medium |
| Denial of service | Very large or compressed supplier file | Size and expansion limits before processing | Low |
| Elevation | Job role changes the active pointer | Separate release role | Low |

## Access matrix

| Actor | Raw | Standard | Compatibility | Candidate | Pointer | Partner files |
|---|---|---|---|---|---|---|
| Supplier | Write own prefix | No | No | No | No | No |
| Extraction job | Write | No | No | No | No | No |
| Standardisation job | Read | Write | No | No | No | No |
| Compatibility job | No | Read | Write | No | No | No |
| Release job | No | Read | Read | Write | No | Write |
| Release role | No | No | Read | Read | Conditional write | Read; write manifest status only |
| Product analyst | No | Read | Read | Read | No | No |
| Partner | No | No | No | No | No | Read own |

## Network, identity and secrets

Jobs run in private subnets with service endpoints. MongoDB accepts private connections only. Delivery uses federated identity. The MongoDB credential is stored in a managed secret, rotated and limited to necessary collections. Keys encrypt raw data, releases and secrets separately.

## Supply chain

Packages are pinned and scanned. Jobs use an approved artifact, not libraries downloaded at run time. Supplier files are data only: spreadsheet macros and archives inside archives are refused.

## Data rights

Each supplier contract states permitted channels, countries and duration. The release build applies them. Web scraping is removed because rights and stability were not shown. Vehicle identification numbers can relate to a person and stay outside the catalogue.

## Incident examples

| Incident | First hour |
|---|---|
| Dangerous fitment published | Roll back, mark version rejected, contact partners, list affected parts and sellers |
| Partner link leaked | Revoke, list downloads, issue new access |
| Database credential exposed | Rotate, review source audit log, stop extraction |

## Acceptance

Access matrix passes, no critical finding is open, a planted safety error is blocked, and partner access stops within one hour.
