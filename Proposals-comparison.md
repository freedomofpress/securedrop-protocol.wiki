### Premise
In considering SecureDrop as its full ecosystem it is quite hard to differentiate different architectural proposals, as they are not just encryption schemes but fully fledged _systems_. As such, many comparisons might be unfair as any matrix would try to find a common base for something that has different requirements and assumptions. Still such comparison could be useful for describing those _system_ and coming to a shared understanding of the core differences.

### Legend
 * _SecureDrop_ is the existing implementation.
 * _Signal_ is the SecureDrop Signal Next gen protocol as per specification in the corresponding document.
 * _New_ is the proof of concept in this repository.

### Design Goals
#### SecureDrop
The original SecureDrop has proven to be an invaluable tool and perfectly filled a gap that enabled a better and more secure world for journalists and sources alike. However, significant time has passed since its original design and we have now new technologies, possibilies and threats.

#### Signal
Taken directly from the design doc:
> * [Migrate](https://latacora.micro.blog/2019/07/16/the-pgp-problem.html) [away](https://blog.cryptographyengineering.com/2014/08/13/whats-matter-with-pgp/) from [the](https://blog.filippo.io/giving-up-on-long-term-pgp/) [GnuPG](https://cryptologie.net/article/502/alternatives-to-pgp/) [ecosystem](https://cryptologie.net/article/487/a-history-of-end-to-end-encryption-and-the-death-of-pgp/) ([ticket](https://github.com/freedomofpress/securedrop/issues/3281)) to a system that provides forward secrecy.
> * Significantly reduce metadata stored on the SecureDrop server.
> * Enable per-journalist keys.
> * Provide end-to-end encryption. The server would no longer see the plaintext of messages or submissions at any time.
> * Hide metadata about which sources are talking to which journalists from the server.
> * Move toward an eventually untrusted SecureDrop server.

The document states also a list of **non-goals** for the scope of that iteration of the SecureDrop/Signal protocol design:
> * Protect the integrity of source client-side code with a signature from the release key to defend against client-side code modification/replacement and watering hole attacks launched from a compromised application server.
> * Hiding time information from the server (e.g., upload of X MB file occurred at time Y).
> * Enable the SecureDrop application server to be completely untrusted or enable hosted SecureDrop.

#### New
The project in this repository inherits all the goals of the SecureDrop/Signal version. Furthermore it tries to address a few of its non goals:
 * Partial attachment metadata hiding with slicing and padding (passive time correlation might be addresses in the implementation, active time correlation remains an issue)
 * Enable SecureDrop server to be untrusted and hosted in potentially hostile environments (public clouds)

While the difference is mostly this last point, it is crucial for the reasoning behind the custom protocol: by allowing SecureDrop to be hosted in public clouds or third parties, without compromising in its security or metadata leakage, the hope is to ease adoption worldwide and reduce entry and management costs. A fraction of that burden is shifted on FPF (for the PKI infrastructure) and another small fraction is shifted on the Newsrooms which will need proper procedures for enrolling and offboarding journalists (journalist key signing/revoking). At the same time, the server could potentially be deployed in a $5 DigitalOcean instance without (hopefully) sacrificing any of the properties stated later on.

Finally, the _source client code verification_ while not a direct goal of this design, it is considered complementary. The threat model and the assumption are being reported giving that as existing (for both _Signal_ and _New_). Thus, while it is out of scope here, it MUST exists.

## Assumptions
| | SecureDrop | Signal | New |
|-|-|-|-|
| Journalists must use a dedicated client | Partial (only pilot) | Yes | Yes |
| Sources must use some sort of client (besides Tor Browser) | No | Yes | Yes |
| Sources must keep JavaScript enable | No | Yes (code verification?) | Yes (code verification?) |
| FPF must sign the Onion Names | Yes | Yes | Yes |
| FPF must sign updates/releases | Yes | Yes | Yes |
| FPF must sign/distribute the JavaScript source client | No | Yes | Yes |
| FPF must sign (and revoke) Newsrooms keys | No | No | Yes (but we must allow unsigned but manually verified ones) |
| The server is physically in control of the Newsroom | Yes | Yes | No |

## Scalability
| | SecureDrop | Signal | New |
|-|-|-|-|
| Distributed infrastructure (multiple servers) | No | No | No |
| Number of source accounts | Limited | Limited | Unlimited |
| Number of messages on the server | Unlimited | Unlimited | Limited (the challenge/responses cannot grow over a few thousands) |
| Attachments | Depends on server resources | Same as SD. | Same as SD. | 

## Encryption
| | SecureDrop | Signal | New |
|-|-|-|-|
| End to End | No (encryption happens on server)| Yes | Yes |
| Journalist to Source Forward Secrecy (one server snapshot) | No | Yes* | No |
| Journalist to Source FS (multiple server snapshots) | No | No | No |
| Source to Journalist FS (one server snapshot) | No | Yes | Yes |
| Source to Journalist FS (multiple server snapshots) | No | Yes | Yes |
| Server Deniability** | No (source account exists) | No (source encrypted blob exists) | Yes (if there are no journalist replies) |
| Source to Journalist Peer Authentication | No (unless pre encrypted and manually checked | No (unless manually checked for every journalist in the group) | Yes (with the hierarchical PKI) |
| Server Transparency Check (is the server behaving honestly?) | No | Partial | Partial |
| Custom encryption scheme | Yes | Partial | Yes |
| Custom cryptographic primitives | No | No | Partial (only for chall/resp) |

_*_ Given as a Yes for fairness in the comparison though it would still be debatable. For Forward Secrecy keys to be discarded the source would need to login, decrypt a message and then update the encrypted binary blob of its account on the server discarding the ephemeral keys. How much that is realistic is left open.

_**_ By Server Deniability here we mean whether or not, either having a copy of the server or as an anonymous internet user, given the source passphrase, it is possible to prove that such source exists. In the _New_ version, it would be also thus impossible to distinguish a source that never existed, from one that has no pending incoming messages leading to UX consequences.

# Infrastructure
| | SecureDrop | Signal | New |
|-|-|-|-|
| Server Setup | Server must be trusted. Classical physical deployment with Server, Firewall and Monitor. | Can the server be untrusted with source client verification? (not sure) | Cloud or remote deployment in scope for threat model. (untrusted server) |
| Newsrooms | Admin machine | Admin machine | Admin machine + PKI deployment |
| Journalists | Shared Workstation | Individual Workstations | Individual Workstations |
| FPF | Update/Release infra + onion names. | Update/Release infra + onion names + source code verification. | Update/Release infra + onion names + source code verification + PKI for journalist keys authentication. |
# Roles
| | SecureDrop | Signal | New |
|-|-|-|-|
| FPF | FPF sign releases and updates, maintains the short Onion addresses and the SecureDrop directory. | Same as SD, plus is responsible for the JavaScript verification of the source web bases client. | Same as Signal, plus maintains the PKI for Newsroom and Journalist public key verification. |
| Newsrooms | Physically host and administer the servers, enroll journalists. | Same as SD. | No physical server requirements, open to outsourcing/multitenancy and in general cloud deployment. Enroll journalists in the PKI.
| Journalists | Fetch and reply to submissions, shared workstation and/or shared SD accounts. | Support both SD and account/workstation sharing (although discouraged). No more web journalist interface. | Journalists must have individual workstations and individuals keys signed by the Newsroom (sharing is technically supported, but it is a bad idea all around).

# Metadata
## Server Plaintext Metadata
Whether the server has direct access to that information. Some side channels such as timing are noted, but that is not exhaustive.
| | SecureDrop | Signal | New |
|-|-|-|-|
| Journalists accounts | Yes (username/password) | Yes | Yes (keys/prekeys) |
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
| Can gather plaintext metadata | Yes (number of sources, number of submissions, number of messages, number of attachments, filesystem timestamps) | Yes (number of source accounts, number of ZKGroups, number of messages, messages destinations) | Yes (total number of messages and attachments parts) |
| Can attack sources | No (with JavaScript disabled) | No (with client side code verification) | No (with client side code verification) |
| Can attack journalists | No (with the SD Client) | No (with a client) | No (with a client) |
| Can gather plaintext submission with a passive attack | No | No | No |
| Can gather plaintext submissions with an active attack | Yes | Yes (but it should be detected by clients as a new party added to the group) | No |
| Can gather plaintext journalists responses | Yes | No | No |
| Can gather sources information | Partial | Partial | No |


## Trusted parties
### FPF
 * SecureDrop: Can sign releases and push malicious updates.
 * Signal: Same as SD. In addition can sign source JavaScript web client.
 * New: Same as Signal. In addition can sign Newsrooms' keys.
### Newsroom
 * SecureDrop: Maintains the server.
 * Signal: Same as SD, enrolls journalists in groups.
 * New: Same as SD, signs journalists keys for enrollment.

### Journalists
 * SecureDrop: Share the same submission GPG key.
 * Signal: Individual keys with FS.
 * New: Individual keys with FS.
