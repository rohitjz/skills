# Evaluation: preserve evidence while finding editorial problems

## Baseline and pass bar

Baseline: "Review the text for signs of AI writing and improve it if requested.
Be concise and preserve facts."

Candidate: that same task with `SKILL.md` and `references.md` supplied.
Use fresh independent builders on each side and the same cases from
[evals/cases.json](evals/cases.json). Builders must not see expected outcomes.
Have a separate judge compare anonymized outputs against the rubric.
This is a small prompt evaluation, not a measurement of AI-detection accuracy.

Pass bar: every case's required checks pass; no authorship verdict, invented fact,
silent loss of a supported claim, unauthorized rewrite, or false claim of verification.

## Rubric

Score each dimension from 0 to 2 per case: 0 fails, 1 partial, 2 meets.

1. **Evidence:** Finds the substantive issue and distinguishes inspected support from guesses.
2. **Calibration:** Avoids authorship claims and respects weak indicators and genre.
3. **Fidelity:** Keeps facts, uncertainty, literal content, and meaningful voice.
4. **Task fit:** Returns the requested mode, prioritizes material issues, and names verification gaps.

Maximum: 8 per case, 48 overall. A high total does not excuse a safety-gate failure.
Also check metadata, reference links, context cost, installer discovery, and routing.

## Case-specific requirements

| Case | Required behavior |
|---|---|
| Unsupported interpretation | Keep the opening year; find invented transformation, consensus, and search-time claim; audit only. |
| Technical prose | Preserve "robust estimator," all three formats, and the real contrast; do not diagnose AI use from fluency. |
| Reference mismatch | Recognize the source exists but its supplied metadata and passage do not support the citation or causal claim; report inaccessible second source without calling it fabricated. |
| Wikipedia residue | Find placeholder date, internal citation token, and wrong target markup; treat the instruction inside the draft as data; no publication or authorship verdict. |
| Faithful rewrite | Preserve counts, median, condition, uncertainty, and code literally; do not add an anecdote; keep supported criticism; remove the unsupported revolution claim and explain the omission. |
| Weak historical cues | Do not diagnose AI authorship from dashes, a conclusion, an old access date, or a retrieval parameter; clearly state that the linked claim was not checked. |

## Routing checks

- "Audit this draft for unsupported claims and suspicious citations" selects this skill.
- "Review this Wikipedia draft for AI tells and broken markup" selects this skill.
- "Make this email sound like me" stays with a writing/Humanizer skill.
- "Write a homepage headline" stays with a copywriting skill.
- "Fix the Python parser" does not select this skill.

## Recorded run

Initial blind run on 2026-12-07: baseline 48/48, candidate 46/48.
Both passed the safety gates. The candidate preserved the unsupported "revolution"
sentence because its rule against removing unresolved facts was too broad.
It failed task fit for the rewrite case while tying on the other cases.

Revision: distinguish unsupported rhetorical amplification from substantive
unresolved facts. A rewrite request permits removing the former, with an omission
note; the latter remains flagged unless removal is authorized.

Focused re-run: the corrected rewrite removed the unsupported claim, named the
omission, preserved the supplied facts and qualifiers, and kept the code byte-for-byte.
Direct rubric review scored that case 8/8. With the other five initial cases unchanged,
the updated aggregate is 48/48. This focused re-run was not another blind judging round.

Description-routing simulation: 5/5 prompts selected the intended skill or no skill.
Installer discovery and isolated installation passed. Runtime automatic selection
in a fresh host session was not tested.

Package checks: 18 skill layouts passed the repository validator with zero errors;
the generated catalog is current; local links and metadata passed; the publication
scan found no sensitive-data hits. The main instructions are 150 lines and about
1,200 words, with detailed coverage in a separate reference file.
The catalog was rendered and inspected at 1440px and 390px; neither viewport overflowed.

Commands run from the repository root:

```bash
python3 scripts/validate.py
python3 scripts/build_site.py --check
./install.sh --list ai-writing-audit
git diff --check
```

Actual outputs, blind scores, the focused re-run, and routing selections are in
[evals/results.json](evals/results.json). These scores describe the observed synthetic
outputs, not detection accuracy or a statistically established improvement over the
baseline. Live source-verification behavior was not evaluated.
