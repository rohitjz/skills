# Catch unsupported claims before polishing the prose

`ai-writing-audit` turns Wikipedia's "Signs of AI writing" into an editorial review.
It finds claims to verify, citation problems, broken markup, and chatbot leftovers.
It can also rewrite a draft without inventing facts or erasing the writer's voice.

It cannot determine whether a person or model wrote a text.

## Install

From the root of [rohitjz/skills](https://github.com/rohitjz/skills):

```bash
./install.sh ai-writing-audit
./install.sh --target copilot ai-writing-audit
```

For another host that supports Agent Skills, place this entire folder at
`<your-skills-directory>/ai-writing-audit/`. Keep the reference files alongside
`SKILL.md`. No runtime dependencies or companion skills are required.

## Use

```text
Use ai-writing-audit to review this draft. List the claims that need checking.
```

```text
Audit this Wikipedia draft for citation and markup problems.
```

```text
Audit and rewrite this passage. Keep its facts, uncertainty, and technical terms.
```

An audit returns evidence-led findings and unresolved verification work.
A rewrite happens only when requested. A simple prose-polishing request belongs
with a writing or Humanizer skill.

## Original examples

These examples are fictional practice material, not claims about real organizations.

### A source mismatch comes before style

Draft:

> The Alder archive opened in 2018, transforming how researchers work. Experts agree
> that it halved search time. [1]

Supplied source:

> The archive opened in 2018 and contains 240 scanned maps.

Audit:

- "Opened in 2018" is supported by the supplied source.
- "Transforming how researchers work" adds an unsupported interpretation.
- "Experts agree" and "halved search time" are not supported. Verify them before publication.

If asked for a rewrite that omits unsupported claims:

> The Alder archive opened in 2018.

Omissions: the claimed transformation, expert consensus, and reduction in search time.
No replacement detail was invented.

### A technical term can stay

Draft:

> The robust estimator tolerates outliers. The service accepts CSV, JSON, and XML.

Audit:

> No material issue found from the supplied text. "Robust estimator" is a technical
> term, and the list identifies three actual formats. Neither warrants an AI-authorship claim.

### A tool marker does not identify the writer

Draft reference:

```text
https://example.org/report?utm_source=chatgpt.com
```

Audit:

> The parameter may indicate that the link passed through ChatGPT's source-discovery
> workflow. It does not establish authorship of the surrounding text. The report and
> its support for the claim still need inspection.

## Source and license

Adapted from Wikipedia contributors' "Signs of AI writing" and its style and markup
companions. See [references.md](references.md) for source links, revision attribution,
changes, and limitations. This folder is licensed [CC BY-SA 4.0](LICENSE), an exception
to the repository's default MIT license.

See [EVAL.md](EVAL.md) for the evaluation rubric and reproducible practice cases.
