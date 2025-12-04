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
