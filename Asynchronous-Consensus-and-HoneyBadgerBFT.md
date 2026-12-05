Four archives publish receipts into a shared audit log. Network delays vary so much that each archive sees a different order of arrivals. How can they deliver the same next page of receipts without deciding that a missing archive must have crashed? HoneyBadgerBFT groups requests into batches and uses randomized agreement to choose whose contributions enter each batch.

## What asynchronous progress assumes

In the paper’s model, messages sent between correct participants eventually arrive, with no fixed upper bound on delay. The participants are known, the channels are authenticated, and at most f of N participants are Byzantine, with N at least 3f + 1. The paper assumes static faults and setup for its threshold cryptography. Randomized termination is a probability-one statement under the relevant component assumptions. A reader can still wait an arbitrarily long time for a particular page. [Miller and colleagues, *The Honey Badger of BFT Protocols*, §§3–4](https://eprint.iacr.org/2016/199)

Each participant encrypts a batch of candidate requests and reliably broadcasts the ciphertext. Reliable broadcast keeps correct recipients from delivering different ciphertexts for one sender in one epoch. An **asynchronous common subset** (ACS) lets replicas select the same proposals from at least N − f distinct senders. The construction couples each sender’s reliable broadcast with binary agreement on whether to include it. A chosen ciphertext can reach different participants at different times. A participant waits for every selected ciphertext it still needs. [HoneyBadgerBFT, Figures 1 and 4](https://eprint.iacr.org/2016/199.pdf)

## Worked example — the first three arrivals differ

Let the archives be Alba, Birch, Cedar, and Delta, with at most one faulty. Alba first hears from Alba, Birch, and Cedar. Delta first hears from Birch, Cedar, and Delta. Each has three contributions. If each archive printed the first three it saw, the audit logs could diverge immediately.

Suppose ACS selects Alba, Cedar, and Delta. When the correct participants know this set, they release decryption shares for its ciphertexts. In this four-member example, two valid shares suffice to decrypt each selected contribution. Fixing the selection while the batches remain encrypted limits opportunities to exclude a batch based on its contents. The selected receipts eventually become readable to participants. [HoneyBadgerBFT, §4.2 and Figure 1](https://eprint.iacr.org/2016/199.pdf)

Assume the decrypted batches contain the following receipt IDs. Alba has 18 and 35, Cedar has 35 and 42, and Delta has 11. Applying the same set union and sorting IDs numerically gives every archive the page **11, 18, 35, 42**. Receipt 35 appears once. Agreement fixed the contributing batches, while a common ordering rule fixed the printed page. A receipt submitted only by Birch could still await inclusion in a later epoch.

## Why the binary agreement version matters

The binary agreement component uses a *common coin*, shared randomness that can help participants converge despite different message schedules. Progress depends on the precise ordering of messages and coin use. Cachin and Zanolini documented a liveness issue in the PODC 2014 version of a binary agreement algorithm used in this line of work and gave a correction. A design review should identify the actual subprotocol and assumptions used to instantiate ACS. [Cachin and Zanolini, *Revisiting Signature-Free Asynchronous Byzantine Consensus*](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2021.51)

## Exercise

Delta’s batch was selected, but Alba has no decrypted copy yet. Can Alba publish the remainder after a local timeout and insert Delta’s receipts later?

**Answer.** Doing so would break the page rule. In the example it would publish 18 as the first receipt when 11 belongs there. Alba can report that the epoch is pending while it obtains the selected ciphertext and enough valid shares. The timeout gives it no evidence that the selected contribution is empty.

Related reading · [Atomic Broadcast and Group Communication](https://github.com/onConsensus/website/wiki/Atomic-Broadcast-and-Group-Communication) · [Fault Models and Quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums)