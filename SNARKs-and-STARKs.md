A prover says that a shipment ledger moved from one state to another and that every transfer obeyed its rules. The verifier has three things to identify before checking a proof. What exactly is the public statement? Which data may the prover keep private? Which program defines a legal transition? Groth16 and a zero-knowledge STARK offer different ways to check an encoded computation. Both depend on the encoding capturing the intended rule. [Groth, EUROCRYPT 2016](https://doi.org/10.1007/978-3-662-49896-5_11) · [Ben-Sasson and colleagues, 2018](https://eprint.iacr.org/2018/046)

## What goes into a proof?

A *witness* is the information the prover uses to satisfy the relation. For a ledger it might include transfer amounts, account records, and paths that authenticate those records under a published root. Public inputs might include the old root, the new root, and the batch number. The verifier also needs the intended circuit or program identity. An application using zero knowledge can still reveal information through its public inputs. A public start and end balance can disclose the net change even when individual transfers stay private.

| Design choice | Groth16 | The 2018 ZK-STARK construction |
| --- | --- | --- |
| How the computation appears | Arithmetic circuit with public and private inputs | Execution trace with boundary and transition constraints |
| What setup the verifier trusts | Preprocessing for the circuit produces proving and verification material | Transparent setup with public parameters and no secret setup trapdoor |
| How the verifier gains assurance | Three proof group elements checked through a pairing equation and the public inputs | Commitments to encoded data and probabilistic consistency checks under the construction’s assumptions |

Transparent setup and zero knowledge answer different questions. The former concerns how parameters are generated. The latter concerns what the verifier learns about the witness. These two published constructions illustrate particular design choices. Proof sizes, costs, and setup requirements vary across the wider families. [Groth, §§2–3](https://doi.org/10.1007/978-3-662-49896-5_11) · [Ben-Sasson and colleagues](https://eprint.iacr.org/2018/046)

## Worked example — three inventory movements

A warehouse starts with 12 units, receives 5, ships 4, and receives 2. An honest execution visits 12, 17, 13, and 15. Suppose the public statement identifies the opening and closing inventory and a binding commitment to the ordered movements. A verifier wants assurance that the warehouse had enough stock for every shipment.

| Step | Constraint the application needs |
| --- | --- |
| Opening | Bind the first balance to 12 and the movements to the public commitment. |
| Each movement | Apply the committed movement in order and constrain the new balance to the permitted integer range. |
| Closing | Bind the final balance to 15. |

A circuit can encode these checks as equations with range constraints. A trace can put one balance on each row and constrain adjacent rows. The range check matters because arithmetic in a finite field wraps around. The business meaning of “available units” requires an explicit choice of allowed values. The proof also cannot tell whether a physical delivery really arrived. That fact enters through the source that committed the movements.

## Exercise

A batch starts at 3, ships 5, receives 5, and ends at 3. Which check distinguishes it from a legal batch that receives 5 before shipping 5?

**Answer.** Both batches have the same endpoints and net movement. Checking only the totals accepts both. Binding the ordered movements and checking every intermediate balance rejects the first history because it passes through −2. It accepts the second history, whose intermediate balance is 8. Either proof construction can express this distinction when the application supplies those constraints.

Related reading · [Polynomial commitments and KZG](https://github.com/onConsensus/website/wiki/Polynomial-Commitments-and-KZG) · [Cryptography and Zero Knowledge](https://github.com/onConsensus/website/wiki/Cryptography-and-Zero-Knowledge)