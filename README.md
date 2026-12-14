# Equality in the Alexandrov–Fenchel inequality

This repository accompanies the manuscript **Equality in the Alexandrov–Fenchel inequality via supercritical and critical-block reductions** (7 December 2026). It contains the paper and the Lean 4 project for its proposed equality characterization in Euclidean mixed volume.

- [Read the paper (PDF)](AF-Equality-Citations-Checked.pdf)
- [Download the Lean project and LaTeX source (ZIP)](AF-Equality-Citations-Checked-Source.zip)

## The equality problem

For $n\ge 2$, fix $n-2$ nonempty compact convex reference sets $\mathbf C=(C_1,\ldots,C_{n-2})$ in $\mathbb R^n$. For nonempty compact convex sets $K,L$, put $Q(K,L)=V_n(K,L,\mathbf C)$. The Alexandrov–Fenchel inequality states

$$
Q(K,L)^2\ge Q(K,K)\,Q(L,L).
$$

The manuscript gives geometric criteria for equality, including when some of the sets have empty interior.

| Result | Equality criterion |
| --- | --- |
| **Theorem 1.1** (p. 2) | Suppose every reference body has nonempty interior and $Q(K,L)>0$. Equality holds exactly when $h_K-a h_L$ agrees with one linear function on the support of the ball mixed area measure $S(B,\mathbf C;\cdot)$. The scale is $a=Q(K,L)/Q(L,L)$. The same scale and linear function work on the support of every test-body mixed area measure. |
| **Theorem 10.1** (p. 40) | For arbitrary nonempty compact convex sets, the equality criterion handles vanishing cross mixed volume, saturated projections, and the remaining critical tuple. |

### The three cases in Theorem 10.1

1. **Zero cross mixed volume.** The mixed-volume dimension criterion detects when $Q(K,L)=0$. Equality then follows from nonnegativity and the Alexandrov–Fenchel inequality.
2. **Saturated subtuple.** In the positive branch, if a nonempty subset of the reference sets has Minkowski sum of affine dimension equal to the number of sets in that subset, orthogonally project away from its direction span. The projected problem has the same equality condition and smaller dimension. Repeat as long as a saturated subtuple exists.
3. **Critical tuple.** In the final dimension, normalize the support-function difference by $a=Q(K,B)/Q(L,B)$. On the support of $S(B,\mathbf C;\cdot)$ for that tuple, equality holds exactly when the difference is a linear function plus one projected support-function difference per maximal critical block. Each block pair has equal intrinsic mixed volume against its block references. The same vector and block pairs work on the entire support.

The proof uses uniform estimates along polytopal approximations. In the critical case, the block corrections are fixed before varying the internal mixed area measures, so the resulting identity can be transferred to the support of the tuple before replacement. Appendix A (pp. 45–55) relates the manuscript's statements to the Lean source.

## Lean 4 formalization

Paths in this table are relative to `AFLean/` inside the ZIP archive.

| What to inspect | File or declaration |
| --- | --- |
| Full-dimensional reference case | `AFEquality/AllFiniteAreas.lean` (`AFEquality.paper_unconditional`), `AFEquality/EuclideanLoritz.lean`, and `checks/ManuscriptTarget.lean` |
| General equality theorem | `AFEquality/PolytopalEndpointExteriorAssembly.lean` (`AFEquality.PolytopalEndpointExteriorAssembly.theorem_ten_one`) |
| Exact statement and recursive certificate | `AFEquality/GeneralTenOneCertificate.lean` (`GeneralTenOneTarget` and `Certificate`) |
| Intrinsic block conditions | `AFEquality/IntrinsicBlockCriterion.lean` and `AFEquality/IntrinsicCriticalTarget.lean` |
| Statement and axiom checks | `AFEquality/ProofGateTenOne.lean` and `checks/TenOneFinal.lean` |

The parameter `m` in Lean is the number of references, so the ambient dimension is `m + 2`. The general declaration proves `mixedEquality C K L ↔ Certificate C K L` for every `m`, `C`, `K`, and `L` in the Euclidean model. The certificate has constructors for the zero, projection, and critical cases. The supplied strict verification transcript records `propext`, `Classical.choice`, and `Quot.sound` as the final declaration's transitive axioms.

### Reproduce the check

Install Lean via [elan](https://github.com/leanprover/elan), extract the ZIP, and open a terminal in `AFLean/`. `lean-toolchain` and `lake-manifest.json` pin Lean and mathlib to v4.19.0 and record the dependency revisions. Run:

```sh
lake exe cache get
lake build AFEquality.ProofGateTenOne AFEquality.PolytopalEndpointExteriorAssembly
lake env lean -DwarningAsError=true checks/TenOneFinal.lean
```

Those commands also work in PowerShell. From a POSIX shell, run `sh verify-ten-one.sh` for the broader regression suite. The archive includes the saved run in `AFLean/verification-ten-one-full-final.txt` and the strict declaration check in `AFLean/verification-ten-one-strict-general.txt`.

## Source and citation

The archive includes the XeLaTeX source, embedded references, a citation guide, and CSV indexes of Lean files and named declarations. See `GUIDE-README.md` after extraction for navigation and typesetting instructions. Cite the manuscript title and date from the PDF, and include the Git commit when pointing to a specific source snapshot.

## 中文简介

本项目研究欧氏空间中 Alexandrov–Fenchel 混合体积不等式的取等条件。定理 1.1 处理满维参照体且交叉混合体积为正的情形。定理 10.1 允许任意非空紧凸集，并依次处理交叉混合体积为零、饱和子组的正交投影降维，以及临界参照组在混合面积测度支撑上的分解。论文附录 A 给出与 Lean 声明的对应关系。解压后可按上面的命令复核定理 10.1。
