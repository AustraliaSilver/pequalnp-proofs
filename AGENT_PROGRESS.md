# AGENT_PROGRESS — L-alg-006 (not committed)

## Environment / desk status (verified 2026-12-11 sandbox)
- Repo already present at /workspace/app (pequalnp-proofs clone).
- Old desk (pequalnp.com/desk, tools/pnp.sh) is RETIRED: returns
  {"state":"retired","refused":"upgrade-tool", ... hub moved to v2}. New tool is `og`
  (opengoat.com), needs GitHub browser sign-in — impossible autonomously here
  (gh token invalid/absent). Public index https://opengoat.com/c/pnp/index.json
  (264 open tasks) and proved.json contain NO L-alg-005/006 statement.
  => Exact posted statement is NOT retrievable. Reconstructed from user prompt prose.
- Sandbox had no python3/lean: apt python3 + elan installed; `lake exe cache get`
  completed (9117 Mathlib files). lake update NOT run (pinned v4.36.0).

## Math analysis
- Semantic Res(lin)_Z on bit PHP: POLY refutation exists (L-alg-004 refuted;
  Search/Helpers/SemanticWeakening.lean `bphp_short`: length <= 2+|E|(3k+2)).
  So any unrestricted lower bound for the SEMANTIC system is false.
- Syntactic system: Defs/SearchQSyn.lean `IsResLinQSynDerivation`
  (ax / bool / res with arbitrary alpha,beta / syntactic weaken / simp).
  It is used NOWHERE else in repo; no helper chain exists yet.
- Existing chain (semantic only):
  - L-lib-081 soundness; L-lib-089 narrow+small-coeff -> rectangle dag;
  - L-lib-090 BW rectangle dag superpoly; BW/Restricted.lean
    `restricted_superpoly`: semantic refutations with width<=4l, coeff<=2^l are
    superpolynomial.
  - L-lib-102 width lower bound (some line wide) — does NOT give all-lines narrow.
- LOOPHOLE (user suspected, cf. nonexistent L-lib-126): unrestricted syntactic
  statement would need width/coeff control that syntactic rules do NOT give for
  free: one weaken step adds arbitrarily many equations (width free), one res step
  uses arbitrary alpha,beta (coeffs free). RectConv blowup (2*card*M+1)^w is then
  useless. Embedding syntactic->semantic gives nothing unrestricted (semantic
  has poly refutations). Hence the provable/correct form MUST carry the
  width<=4l, coeff<=2^l restriction (same as BW restricted_superpoly / L-lib-091).

## Target proved here (restricted syntactic form)
forall p, exists l, forall pi,
  IsResLinQSynRefutation (BPHP (2^l+1) l) pi ->
  (forall L in pi, L.length <= 4l /\ forall e in L, forall v, (e.1 v).natAbs <= 2^l) ->
  p.eval (2^l) < pi.length

## Proof plan (top-down)
1. litQEq_holds_iff: QEq.Holds a (litQEq (v,b)) <-> a v = b.
2. syn_to_sem: SynDeriv F pi -> exists rho, SemDeriv F rho /\ (pi lines subset rho)
   /\ rho.length <= pi.length + 1 /\ extra lines are litQEq lines of one clause C0 in F.
   Cases: ax/res identical; weaken syntactic => semantic weaken; simp => semantic
   weaken (dropped eqs 0=c/=0 never hold); bool: weaken any earlier line to the
   tautology [v=0,v=1]; if prefix empty, first insert clause line of C0 (needs hF).
3. Main: apply BW.restricted_superpoly to p+1, transfer bounds to rho
   (extra clause line: BPHP clause card <= 2l <= 4l, coeffs 0/1 <= 2^l),
   conclude p.eval < pi.length by omega from eval(p+1)=eval p +1 and rho.length<=pi.length+1.

Pi.length vs resLinQSize: statement uses line count (as in L090/L091).
Check: local `lake env lean` build + #print axioms in draft only (removed after).
Desk check (`og check` / pnp.sh) unavailable: retired desk + no GitHub auth + no Docker.

## Result (2026-12-11)
- lean/PEqualNP/Outside/L_alg_006.lean compiles: `lake env lean` exit 0 (3.3s,
  after removing blanket `import Mathlib`), `lake build PEqualNP.Outside.L_alg_006` OK.
- Axioms (draft copy with #print, removed from final): [propext, Classical.choice, Quot.sound].
- Official guard format_py simulated with imports
  [PEqualNP.Defs.SearchQSyn, PEqualNP.Search.Helpers.BW.Restricted]: exit 0.
- No sorry/admit/native_decide/axiom/# commands/quotes. Helpers inside
  namespace PEqualNP.Outside.L_alg_006; main theorem last, full name.
- Caveat: exact desk statement/imports for L-alg-006 unavailable (desk retired,
  og needs human GitHub sign-in). Proved statement carries width<=4l & coeff<=2^l
  restriction; unrestricted syntactic form is NOT claimed (see loophole above).
  If desk imports differ, adjust import lines only.

## L-alg-005
- BLOCKED on statement retrieval: same retired desk / og auth wall. No faithful
  statement available in repo, notes, public index, or proved.json.
  Next step when auth available: `og next`/show the alg task, re-read exact
  statement+imports, then repeat Pha 3-5. Guessing a statement was rejected.

## Iteration log
- build1 (import Mathlib): 8m11s, errors: mem_cons_self arity, weaken C implicit,
  subst pi0 failure, List.length_eq_zero unknown, filter decide form, omega on 2^l, litQEq qualify.
- build2 (no Mathlib import, pi0 via by_cases on wrong pi): 13s; pi vs pi-inaccessible mixup.
- build3: naming pi0 in induction pattern rejected (3 expected names).
- build4: bool case rewritten branching on rho=[] (no pi0 name needed); 1 omega error.
- build5: simp only [List.length_cons] at hlen; PASS.
