A public drawing needs an outcome that everyone can verify. A randomized consensus protocol sometimes needs participants to learn the same unpredictable bit after reaching a particular step. Both use shared randomness. The moment at which the randomness becomes knowable matters in different ways for each application.

## A public beacon round

A randomness beacon publishes a sequence of round numbers and verifiable outputs. In drand, participants hold shares of a group signing key. For a given round, enough valid partial BLS signatures on the prescribed message combine into one group signature. Any qualifying subset produces the same signature for that key and message. The protocol derives the round’s randomness by hashing the signature. A client starts with authenticated chain information, including the public key and signature scheme, and verifies the round it requested. In chained mode the signed input also depends on the previous signature. In unchained mode the round can be verified independently with the appropriate chain information. [drand protocol specification](https://docs.drand.love/docs/specification/)

## Worked example — assigning a public review slot

Four journals share one review slot. Before the draw they publish an ordered list — Alder, Birch, Cedar, Elm — and agree to use round 240 of a particular beacon. Their rule takes the last two bits of the verified output. The four possible bit pairs map to the four journals in order. Under a uniform output, each journal gets exactly one quarter of the possible outcomes.

| What arrives | What the organiser can conclude |
| --- | --- |
| A valid round 239 output ending in 00 | Round 239 is authentic. The chosen draw uses round 240. |
| A message claiming round 240 ends in 10 | The organiser still needs to verify the signature using the agreed beacon and derive the output. |
| A verified round 240 output ending in 10 | Binary 10 is index 2, counting from zero. Cedar gets the slot. |

A second organiser can reproduce the selection even if a different group of participants supplied the signature shares. Publishing the list beforehand matters. If journals could reorder their names after seeing 10, the round would remain verifiable while the allocation rule allowed the winner to change. A slow beacon also delays this drawing unless the organisers agreed in advance on a fallback rule.

## Where a common coin fits into consensus

In randomized agreement, a coin belongs to a particular protocol instance and round. When the voting rules leave participants without a decision, the protocol can use a shared random value to bring their next choices together. A safe decision still requires the voting evidence specified by the agreement algorithm. If a public beacon has already revealed its value before the step at which a proof requires unpredictability, plugging that value into the protocol changes the assumptions of the proof. Cachin, Kursawe, and Shoup give an asynchronous agreement construction with a threshold coin and explicit conditions on when the adversary can predict its output. [Cachin, Kursawe, and Shoup, *Random Oracles in Constantinople*](https://research.ibm.com/publications/random-oracles-in-constantinople-practical-asynchronous-byzantine-agreement-using-cryptography)

## Exercise

A teaching beacon needs three shares from five participants. Only two are reachable at the drawing deadline. One journal suggests using the earlier round, whose result is already public. Can either the two shares or that suggestion establish the winner under the published rule?

**Answer.** Two shares cannot reconstruct round 240. The earlier output proves a different round and selecting it now would give the organisers a choice after seeing a result. Under the stated rule the draw is pending. A preannounced postponement policy could explain what happens next while preserving a single interpretation for all four journals.

Related reading · [Verifiable randomness and leader selection](https://github.com/onConsensus/website/wiki/Verifiable-Randomness-and-Leader-Selection) · [Asynchronous consensus and HoneyBadgerBFT](https://github.com/onConsensus/website/wiki/Asynchronous-Consensus-and-HoneyBadgerBFT)