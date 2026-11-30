# Examples for Basic Limit Properties (Box 3)

## Properties 1-5: Convergent Sequences

### Property 1: Sum
**Statement:** If $\lim a_n = A$ and $\lim b_n = B$, then $\lim(a_n + b_n) = A + B$.

**Example:** Let $a_n = \frac{1}{n}$ and $b_n = \frac{1}{n^2}$. Then:
- $\lim a_n = 0$ and $\lim b_n = 0$
- $\lim\left(\frac{1}{n} + \frac{1}{n^2}\right) = 0 + 0 = 0$

---

### Property 2: Difference
**Statement:** If $\lim a_n = A$ and $\lim b_n = B$, then $\lim(a_n - b_n) = A - B$.

**Example:** Let $a_n = 2 + \frac{1}{n}$ and $b_n = \frac{1}{n}$. Then:
- $\lim a_n = 2$ and $\lim b_n = 0$
- $\lim\left(\left(2 + \frac{1}{n}\right) - \frac{1}{n}\right) = 2 - 0 = 2$

---

### Property 3: Product
**Statement:** If $\lim a_n = A$ and $\lim b_n = B$, then $\lim(a_n b_n) = AB$.

**Example:** Let $a_n = 1 + \frac{1}{n}$ and $b_n = 2 + \frac{1}{n^2}$. Then:
- $\lim a_n = 1$ and $\lim b_n = 2$
- $\lim\left(\left(1 + \frac{1}{n}\right)\left(2 + \frac{1}{n^2}\right)\right) = 1 \cdot 2 = 2$

---

### Property 4: Quotient
**Statement:** If $\lim a_n = A$ and $\lim b_n = B$ with $B \neq 0$, then $\lim \frac{a_n}{b_n} = \frac{A}{B}$.

**Example:** Let $a_n = 2 + \frac{1}{n}$ and $b_n = 3 + \frac{1}{n^2}$. Then:
- $\lim a_n = 2$ and $\lim b_n = 3$
- $\lim \frac{2 + \frac{1}{n}}{3 + \frac{1}{n^2}} = \frac{2}{3}$

---

### Property 5: Constant Multiple
**Statement:** If $\lim a_n = A$, then $\lim(c \cdot a_n) = c \cdot A$ for any constant $c$.

**Example:** Let $a_n = \frac{1}{n}$ and $c = 3$. Then:
- $\lim a_n = 0$
- $\lim 3 \cdot \frac{1}{n} = 3 \cdot 0 = 0$

---

## Properties 8-13: Divergent Sequences

### Property 8: Sum with One Divergent Sequence
**Statement:** If $a_n \to \pm\infty$ and $b_n \to L$ for some finite limit $L$, then $(a_n + b_n) \to \pm\infty$.

**Example:** Let $a_n = n$ and $b_n = \frac{1}{n}$. Then:
- $a_n \to \infty$ and $b_n \to 0$
- $n + \frac{1}{n} \to \infty$ (the finite limit is "swallowed" by the divergence)

---

### Property 9: Sum of Two Divergent Sequences (Same Direction)
**Statement:** If $\lim a_n = \lim b_n = \pm\infty$, then $\lim(a_n + b_n) = \pm\infty$.

**Example:** Let $a_n = n$ and $b_n = n + 1$. Then:
- Both $a_n \to \infty$ and $b_n \to \infty$
- $n + (n+1) = 2n + 1 \to \infty$

---

### Property 10: Sum of Two Divergent Sequences (Opposite Directions)
**Statement:** If $a_n \to \infty$ and $b_n \to -\infty$, then the limit of $(a_n + b_n)$ is indeterminate.

**Examples:** This form $\infty - \infty$ is indeterminate because the result depends on the specific sequences.
- Let $a_n = n$ and $b_n = -n + 1$. Then $n + (-n+1) = 1 \to 1$ (converges to a finite limit).
- Let $a_n = n$ and $b_n = -2n$. Then $n + (-2n) = -n \to -\infty$ (diverges to negative infinity).
- Let $a_n = n^2$ and $b_n = -n$. Then $n^2 + (-n) = n^2 - n = n(n-1) \to \infty$ (diverges to positive infinity).

---

### Property 11: Product with Positive Finite Limit
**Statement:** If $a_n \to \pm\infty$ and $b_n \to L > 0$, then $(a_n b_n) \to \pm\infty$.

**Example:** Let $a_n = n$ and $b_n = 2$. Then:
- $a_n \to \infty$ and $b_n \to 2 > 0$
- $n \cdot 2 = 2n \to \infty$

---

### Property 12: Product with Negative Finite Limit
**Statement:** If $a_n \to \pm\infty$ and $b_n \to L < 0$, then $(a_n b_n) \to \mp\infty$.

**Example:** Let $a_n = n$ and $b_n = -2$. Then:
- $a_n \to \infty$ and $b_n \to -2 < 0$
- $n \cdot (-2) = -2n \to -\infty$ (the sign flips due to the negative multiplier)

---

### Property 13: Product with Limit Zero
**Statement:** If $a_n \to \pm\infty$ and $b_n \to 0$, then the limit of $(a_n b_n)$ is indeterminate.

**Examples:** This form $\infty \cdot 0$ is indeterminate because the result depends on the specific rates of divergence and convergence.
- Let $a_n = n$ and $b_n = \frac{1}{n}$. Then $n \cdot \frac{1}{n} = 1 \to 1$ (converges to a finite limit).
- Let $a_n = n$ and $b_n = \frac{1}{n^2}$. Then $n \cdot \frac{1}{n^2} = \frac{1}{n} \to 0$ (converges to zero).
- Let $a_n = n$ and $b_n = \frac{1}{\sqrt{n}}$. Then $n \cdot \frac{1}{\sqrt{n}} = \sqrt{n} \to \infty$ (diverges to infinity).
