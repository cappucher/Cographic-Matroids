# A Blueprint for the Regularity of Cographic Matroids

This blueprint was written for the [Seymour Project](https://github.com/Ivan-Sergeyev/seymour), which aims to formalize Seymour's Matroid Decomposition Theorem in Lean4. Thanks to [Martin Dvorak](https://github.com/madvorak) and others on the Lean4 Zulip channel for helping me pick out this project. The .sty file was written by [Evan Chen](https://github.com/vEnhance).

## An Overview of the Proof
This blueprint proves that every cographic matroid is regular.
We go through the following steps in our proof:

1. Choose a basis and write the representation in standard form. Any binary matroid can be represented by a matrix whose left block is an identity matrix on a selected basis $X$.
2. Describe the orthogonal complement of the row space. This orthogonal complement encodes exactly the linear dependencies that correspond to the dual matroid.

3. Construct the dual standard representation. We can obtain a standard form matrix representing the dual matroid $M^*$ by writing the orthogonal complement as the row space of another block matrix.

4. Show that dualizing the standard matrix gives the true matroid dual by using the fact that dependence in vector matroids is witnessed by linear combinations of rows that vanish in specific columns.

5. Show that regularity is preserved under duality. Regular matroids admit totally unimodular (TU) representations. Since TU-ness is preserved under the operations used above (sign changes and transposition), the dual matroid also has a TU representation and is thus regular.

6. We can now conclude that all cographic matroids are regular. By definition, cographic matroids are exactly the duals of graphic matroids. Because regularity is preserved under duality and graphic matroids are known to be regular, every cographic matroid is therefore regular.

## References

[K. Truemper – Matroid Decomposition](https://www2.math.ethz.ch/EMIS/monographs/md/)

[J. Oxley – Matroid Theory](https://doi.org/10.1093/acprof:oso/9780198566946.001.0001)