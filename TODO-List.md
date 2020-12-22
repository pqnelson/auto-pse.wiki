Some things to consider implementing:

1. Mathematics
   - [ ] Computer the Euler-Mascheroni constant
   - [ ] Polynomials
     + If using sparse representation with `defclass` or `defstruct`, I may have to reconsider how pattern matching works.
     + [ ] Polynomial Factorization (Cantor–Zassenhaus algorithm, [Hensel lemma](https://en.wikipedia.org/wiki/Hensel%27s_lemma), Trager's algorithm, Wang's algorithm)
     + Gröbner basis?
   - [ ] Differentiation
   - [ ] Integration (treat integration as a thunk, if we can't do it symbolically? This way, if the user wants to differentiate it, we could take advantage of the fundamental theorem of calculus)
     - [ ] Numerical integration
     - [ ] Symbolic integration
       + [arXiv:1712.01752](https://arxiv.org/abs/1712.01752)
       + [Rubi](https://rulebasedintegration.org/)? and its [rules](https://rulebasedintegration.org/integrationRules.html)?
     - [ ] Obeys the fundamental theorem of calculus?
   - Special Functions and Polynomials
     + [ ] Use GSL for special functions? (Gamma, PolyGamma, Zeta, etc.)
     + [ ] Hermite Polynomial
     + [ ] Laguerre Polynomial
     + [ ] Legendre Polynomials
     + [ ] Chebyshev polynomials
     + [ ] Jacobi polynomials
     + [ ] Riemann Zeta function
     + [ ] Gamma function
     + [ ] Lambert W function
     + [ ] Jacobi Elliptic functions
     + [ ] Polylogarithm
   - [ ] Linear Algebra algorithms
2. Physics
   - [X] Fetch latest definitions of universal constants
     + [ ] Automate this
   - [ ] Find source of celestial data