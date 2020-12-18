Welcome to the auto-pse wiki! Random papers that I have come across:

- [Solving Symbolic Equations with PRESS](http://www.research.ed.ac.uk/portal/files/413486/Solving_Symbolic_Equations_%20with_PRESS.pdf)
- [Richardson's Theorem](https://en.wikipedia.org/wiki/Richardson%27s_theorem) implies solving equations is impossible, in general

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
   - [ ] Use GSL for special functions? (Gamma, PolyGamma, Zeta, etc.)
   - [ ] Linear Algebra algorithms
2. Physics
   - [X] Fetch latest definitions of universal constants
     + [ ] Automate this
   - [ ] Find source of celestial data