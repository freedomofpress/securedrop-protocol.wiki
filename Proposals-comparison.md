# Encryption
| | SecureDrop | Signal | New |
|-|-|-|-|
| End to End | No (encryption happens on server)| Yes | Yes |
| Journalist to Source FS (one server snapshot) | No | Yes* | No |
| Journalist to Source FS (multiple server snapshots) | No | No | No |
| Source to Journalist FS (one server snapshot) | No | Yes | Yes |
| Source to Journalist FS (multiple server snapshots) | No | Yes | Yes |
| Server Deniability | No (source account exists) | No (source encrypted blob exists) | Yes (if there are no journalist replies) |

# Roles
| | SecureDrop | Signal | New |
|-|-|-|-|
| FPF | FPF sign releases and updates, maintains the short Onion addresses and the SecureDrop directory. | Same as SD, plus is responsible for the JavaScript verification of the source web bases client. | Same as Signal, plus maintains the PKI for Newsroom and Journalist public key verification. |
| Newsrooms | Physically host and administer the servers, enroll journalists. | Same as SD. | No physical server requirements, open to outsourcing/multitenancy and in general cloud deployment. Enroll journalists in the PKI.
| Journalists | Fetch and reply to submissions, shared workstation and/or shared SD accounts. | Support both SD and account/workstation sharing (although discouraged). No more web journalist interface. | Journalists must have individual workstations and individuals keys signed by the Newsroom (sharing is technically supported, but it is a bad idea all around).

# Metadata

| | SecureDrop | Signal | New |
|-|-|-|-|

## Server Plaintext Metadata
| | SecureDrop | Signal | New |
|-|-|-|-|
| Journalists accounts | Yes (username/password) | Yes |(keys/prekeys) | Yes (keys/prekeys) |
| Source accounts | Yes (codename) | Yes (encrypted blob on server) | No |
| Conversations/Groups | Yes | Yes (ZKGroups, only the number is supposedly known) | No |
| Message content | No (NO FS) | No (Partial FS) | No (Partial FS) |
| Message sender | Yes | No | No |
| Message receiver | Yes | Yes (the target group) | No |
| Message date | | | |
| Attachment size/number | Yes | Yes | No (but could be correlated) |
# Threat model
## Untrusted parties
### Malicious source
| | SecureDrop | Signal | New |
|-|-|-|-|
| Can gather metadata | No | No | No (if the chal/resp holds) |
| Can gather information | No | No | No |
| Can gather and try to decrypt later (NO FS) | No | No | No |
| Can disrupt service | Yes (denial of service due to server computations, spam submissions) | Yes (pre-key exhaustion, spam) | Yes (pre-key exhaustion, spam) |
| Can send malicious attachments/disinformation | Yes | Yes | Yes |

### Server
| | SecureDrop | Signal | New |
|-|-|-|-|
| Can gather plaintext metadata | Yes (number of sources, number of submissions, number of messages, number of attachments, filesystem timestamps) | Yes (Number of source accounts, number of ZKGroups, number of messages, messages destinations) | Yes (total number of messages and attachments parts) |
| Can attack sources | Yes social engineering on activating JavaScript/downloading and running malicious files) | No (with client side code verification) | No (with client side code verification) |
| Can attack journalists | No (with the SD Client) | No (with a client) | No (with a client) |
| Can gather plaintext submission with a passive attack | No | No | No |
| Can gather plaintext submissions with an active attack | Yes | Yes (but it should be detected by clients as a new party added to the group) | No |

## Trusted parties
### FPF
 * SecureDrop: FPF can sign releases and push malicious updates.
 * Signal: Same as SD. In addition can sign source Javascript web client.
 * New: Same as Signal. In addition can sign Newsrooms' keys.
### Newsroom
 * SecureDrop: Maintain the server.
 * Signal: Same as SD, enrolls journalists in groups.
 * New: Same as SD, signs journalists keys for enrollment.

### Journalists
 * SecureDrop: Share the same submission GPG key.
 * Signal: Individual keys with PFS.
 * New: Individual keys with PFS.
