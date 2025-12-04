
## Schnorr Protocol (Intuition, Formulas & Example)

A Schnorr protocol is a classic Σ-protocol used to prove knowledge of a secret exponent \(x\) such that

\[
Y = g^x \bmod p,
\]

without revealing \(x\) itself.

- \(p\): a large prime  
- \(g\): a public generator of a cyclic group  
- \(x\): the prover’s secret key (kept secret)  
- \(Y\): the corresponding public key (made public)

The security relies on the **discrete logarithm problem**: given \(g\) and \(Y\), it is computationally infeasible to find \(x\) such that \(Y = g^x \bmod p\) when \(p\) is large.

**Analogy:**  
Think of \(g\) as a common “starting color,” \(x\) as your private “amount of black paint” you mix in, and \(Y\) as the final mixed color. Everyone sees \(Y\) and knows it started from \(g\), but they cannot recover the exact mixing recipe \(x\).

---

### Protocol Overview: Commit–Challenge–Response

The Schnorr protocol follows three steps:

1. **Commit (Prover → Verifier)**  
   - Prover chooses a fresh random \(r\) from \(\{0, \dots, q-1\}\), where \(q\) is the group order.  
   - Computes the commitment:  
     \[
     R = g^r \bmod p.
     \]  
   - Sends \(R\) to the verifier.

2. **Challenge (Verifier → Prover)**  
   - Verifier picks a random challenge \(c\) (typically from \(\{0, \dots, q-1\}\)).  
   - Sends \(c\) to the prover.

3. **Response (Prover → Verifier)**  
   - Prover computes:  
     \[
     s = r + c \cdot x \pmod q
     \]  
   - Sends \(s\) back to the verifier.

4. **Verification (Verifier)**  
   The verifier checks the equation:  
   \[
   g^s \stackrel{?}{=} R \cdot Y^c \bmod p.
   \]  
   - If the equality holds, the verifier is convinced that the prover knows \(x\).  
   - Yet, the transcript does not reveal \(x\) itself, preserving **zero-knowledge** (informally).

---

### Small Toy Example (for Intuition Only)

This example uses tiny numbers just to show the structure. Real systems use huge parameters.

- Let \(p = 17\) (prime), \(g = 2\) (generator).  
- Prover’s secret: \(x = 5\).  
- Public key:  
  \[
  Y = g^x \bmod p = 2^5 \bmod 17 = 32 \bmod 17 = 15.
  \]

#### Step 1: Commit

- Prover chooses random \(r = 3\).  
- Computes:  
  \[
  R = g^r \bmod p = 2^3 \bmod 17 = 8.
  \]  
- Sends \(R = 8\) to the verifier.

#### Step 2: Challenge

- Verifier sends a random challenge, say \(c = 4\).

#### Step 3: Response

- Prover computes:  
  \[
  s = r + c \cdot x = 3 + 4 \cdot 5 = 3 + 20 = 23.
  \]  
  (In a real group, this is taken modulo the group order \(q\); here we just keep 23.)

- Prover sends \(s = 23\) to the verifier.

#### Step 4: Verify

The verifier checks whether:

\[
g^s \equiv R \cdot Y^c \pmod{p}.
\]

Compute each side (conceptually):

- Left-hand side:  
  \[
  g^s = 2^{23} \bmod 17.
  \]
- Right-hand side:  
  \[
  R \cdot Y^c = 8 \cdot 15^4 \bmod 17.
  \]

In this small group, these two values do match, so the verifier accepts the proof. The important point: the verifier is convinced the prover knows \(x = 5\), but learns nothing new about the value of \(x\).

---

### From Protocol to Signature (Schnorr Signatures)

The same structure can be turned into a **signature scheme** by replacing the interactive challenge with a hash function:

- Instead of the verifier sending a random \(c\), the signer computes  
  \[
  c = H(\text{message} \\|\\ R),
  \]  
  where \(H\) is a cryptographic hash function.
- The signer then computes \(s = r + c \cdot x \pmod q\) as before.
- The **signature** on the message is \((R, s)\).

Anyone with the public key \(Y\) can verify the signature by checking:

\[
g^s \stackrel{?}{=} R \cdot Y^c \bmod p,\quad \text{where } c = H(\text{message} \\|\\ R).
\]

This non-interactive version is what we usually refer to as a **Schnorr signature**, and it forms the basis for many modern cryptographic constructions.
