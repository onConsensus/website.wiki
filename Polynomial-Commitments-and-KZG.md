A publisher posts a short commitment to a table of values. Later, a reader asks for one entry and wants to check the answer without downloading the table. A polynomial commitment can support this exchange. First the application identifies each row with a distinct field point and represents the table by a polynomial whose evaluations at those points are the row values. The reader must know the encoding and which commitment belongs to the intended table.

## How one opening works

The Kate–Zaverucha–Goldberg (KZG) construction uses public parameters that support a specified maximum polynomial degree. Those parameters encode powers of a hidden setup value using group elements. They let a publisher compute a single group element that commits to a polynomial. The usual unblinded commitment is deterministic. If the only possibilities are two publicly known tables, an observer can commit to each candidate and compare the result. Applications that require confidentiality need to address what their data and openings disclose. [Kate, Zaverucha and Goldberg, §3](https://iacr.org/archive/asiacrypt2010/6477178/6477178.pdf#page=1)

Suppose the publisher claims that polynomial $f$ has value $y$ at point $z$. The polynomial $f(X)-y$ is divisible by $X-z$ exactly when the claim is true. The publisher makes the opening proof by committing to the quotient polynomial. A verifier uses a bilinear pairing to check the relation between the original commitment, the claimed opening and the proof. In the basic construction the commitment and the single-point proof each occupy one group element as the degree grows. The public parameters still have a degree limit, and the binding argument depends on the cryptographic assumptions and correct setup with its secret unavailable. [Kate, Zaverucha and Goldberg, §§3.2–3.3](https://iacr.org/archive/asiacrypt2010/6477178/6477178.pdf#page=1)

## Worked example — a row numbered four

For pencil-and-paper arithmetic, use integers modulo 17 and let $f(X)=X^2+2X+3$. Row four has value $16+8+3=27$, which reduces to 10. To see why a proof exists, check the identity

$$
f(X)-10=(X-4)(X+6) \pmod {17}.
$$

Multiplying the right side gives $X^2+2X-24$. The constant on the left is $-7$, and the two constants differ by 17. The quotient is therefore $X+6$. If the publisher announced 11 at that same row, subtracting 11 would leave remainder $10-11=16$ modulo 17 when divided by $X-4$. The claimed division would fail. This small field illustrates the algebra. An actual KZG opening sends a group element representing the quotient under the public parameters.

## From a row to an Ethereum blob

Ethereum's EIP-4844 defines a point-evaluation operation. Its inputs include a versioned hash, commitment, point, value and proof. The operation checks the commitment against the identifier and verifies the claimed evaluation. A contract drawing a conclusion about a particular blob must also connect the identifier it accepts to the application record it cares about. Delivering the rest of the blob to readers is a separate job performed by the data-availability system. [EIP-4844, point evaluation](https://eips.ethereum.org/EIPS/eip-4844#point-evaluation-precompile)

## Exercise

In a cryptographic-size field, a reader has a verified opening for row four of an otherwise unknown quadratic and the correct commitment. Can the reader calculate row five from that evidence and report that another reader can download the table?

**Solution.** One evaluation of an unknown quadratic leaves several possible polynomials. For example, adding $X-4$ changes row five and leaves row four unchanged. The commitment binds the publisher to its chosen polynomial, but the opening supplies only the requested value. The reader needs another opening or sufficient polynomial data for row five, and separate evidence of availability for the table.

Related reading · [Data availability and rollups](https://github.com/onConsensus/website/wiki/Data-Availability-and-Rollups) · [Cryptography and zero knowledge](https://github.com/onConsensus/website/wiki/Cryptography-and-Zero-Knowledge)