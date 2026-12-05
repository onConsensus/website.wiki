Five maintainers share authority over a software release. They want any three of their devices to be able to sign a release manifest while users keep a single verification key. A threshold signature gives the maintainers this arrangement. Each device holds a private key share. During signing, the participating devices keep those shares local and jointly produce one signature that a user can verify under the group's public key. [Komlo and Goldberg, *FROST*](https://eprint.iacr.org/2020/852)

## What happens in the two rounds?

FROST is a threshold protocol for Schnorr signatures. In the first round, each selected device generates a pair of fresh secret values called nonces. It sends the corresponding public commitments to the coordinator. A commitment reserves a contribution for the signing session. At this point the device has given the coordinator no signature share and can still decline the requested message.

In the second round, the coordinator distributes the exact message bytes and an ordered list of participants' commitments. Each device checks the list, including its own entry, and applies its release policy to the message. It then computes its signature share. The calculation binds the share to the message, the commitments and the participant set. The coordinator combines the shares into a single Schnorr signature. A nonce pair is for one signing operation. The RFC specifies erasure after use. [RFC 9591, §§5.1–5.3](https://www.rfc-editor.org/rfc/rfc9591.html#section-5)

## Worked example — one missing maintainer

Ada, Bo, Cy, Dee and Eli hold shares of a three-of-five key. The application encodes a release as a project identifier, version number and artifact digest in an agreed format. Ada, Bo and Cy supply commitments for version 8. The coordinator includes those three in its signing package. Ada and Bo return signature shares. Cy goes offline before returning theirs.

| Evidence now available | What the release service can do |
| --- | --- |
| Cy's public commitments | Show Cy participated in round one. They carry no approval of the release. |
| Ada's and Bo's signature shares | Account for two responses to that particular package. The coordinator still needs Cy's response to complete it. |
| Dee is online and willing to sign | Start a new session with Ada, Bo and Dee. The new package and fresh nonces yield three shares that can be combined. |

A customer receiving the completed signature verifies the group key and the manifest bytes, then compares the downloaded artifact's digest with the signed digest. The final signature has no field listing Ada, Bo and Dee. A release process that must identify its reviewers needs a separate authenticated record connecting their identities to that version and digest. [RFC 9591, §§5–7](https://www.rfc-editor.org/rfc/rfc9591.html#section-5)

## Exercise

Suppose all five devices were provisioned correctly. Three validly sign a message containing only the text “release 8.” Can a customer use that signature to distinguish two downloads with different contents that are both labeled version 8?

**Solution.** Both downloads can be presented alongside exactly the same signed text. The customer has no signed value to compare with either file. Including the project's identifier, version and artifact digest in the message lets the customer check which bytes the signers approved. The threshold governs how the group exercises its key. The message format determines what that authorization covers.

Related reading · [Distributed key generation](https://github.com/onConsensus/website/wiki/Distributed-Key-Generation) · [Fault models and quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums)