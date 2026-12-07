When Lina starts an encrypted conversation with Niko, her device needs a public key for Niko’s account. A directory can answer that lookup and still leave Lina with two questions. Did it give other people the same answer? If the key changes tomorrow, who can tell whether Niko requested the change? Key transparency gives clients evidence about the directory’s answers. CONIKS, a 2015 research design, assigns different checks to the person looking up a key, the account holder, and observers comparing directory views.

## What a lookup proves

CONIKS divides time into epochs. For each epoch the provider signs a commitment to its directory, including the tree root and a hash of the preceding signed tree root. A lookup returns evidence linking a name and its key data to that epoch’s root. The provider also proves that it derived the tree position correctly for the requested name. This lets a client check a specific answer while keeping the full roster of account names out of public view.

On first contact, a valid proof establishes which key the provider committed to for an account in that view. Lina still needs a reason to associate the account with the Niko she knows. For a sensitive introduction, they might compare a key fingerprint over a channel on which they already recognize each other. Even a perfectly consistent directory could have enrolled the wrong person under a name.

## What changes after enrollment

Niko knows which key changes he requested. His client can periodically check his own binding against successive epochs and flag an unexpected replacement. Under the paper’s default change policy, a provider can process recovery when an old device is lost. Under its strict policy, a key change requires a signature authorized by an existing key. Losing the only eligible signing key can therefore prevent recovery through that policy. The choice changes what evidence Lina can expect when Niko replaces a device. [CONIKS, sections 3 and 4](https://www.usenix.org/conference/usenixsecurity15/technical-sessions/presentation/melara)

## Worked example

At epoch 41, Lina and Niko independently obtain a proof for his key K1. At epoch 42, Lina sees K2 and Niko sees K1. They first compare the provider identity, the epoch, and the signed roots. If those match, two valid proofs for different values at the same unique position would contradict the directory commitment under its cryptographic assumptions. A mismatched epoch or an invalid lookup proof calls for a different diagnosis.

If the provider signed different roots for the same epoch, the two signed statements are evidence of equivocation. Either view could be internally consistent with epoch 41. Comparing signed views across observers makes that conflict visible. Conversely, if both see K2 in the same view, they still need evidence that the change followed Niko’s selected policy. Niko’s own observation can be decisive when recovery permits an unsigned change request.

WhatsApp’s 2023 deployment report describes a related design with an auditable key directory, inclusion and key-history proofs, and a publicly auditable record of directory changes. The report describes manual security-code comparison as a complementary check. These are properties of that deployment and its AKD construction. [Engineering at Meta](https://engineering.fb.com/2023/04/13/security/whatsapp-key-transparency/)

## Exercise

Both clients verify the same current root and a valid lookup for K2. Niko says he lost the device holding K1. Which question can the clients settle with those proofs, and which evidence would help settle the recovery question?

**Answer.** The proofs establish that this directory view binds Niko’s account to K2. To assess recovery, identify the key-change policy in force before the loss. Under the strict policy, verify the required change authorization. Under provider-assisted recovery, ask Niko over an independently authenticated channel whether he requested it and examine the recovery record.

## Related pages

- [Merkle Trees and Transparency Logs](https://github.com/onConsensus/website/wiki/Merkle-Trees-and-Transparency-Logs)
- [Witness Cosigning and Collective Authority](https://github.com/onConsensus/website/wiki/Witness-Cosigning-and-Collective-Authority)