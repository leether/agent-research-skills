# Sources & Attribution

This project distills reusable Claude Code skills from prior open-source work
on LLM-agent-driven research automation. The original `SKILLS_DESIGN.md`
describes these as "17 GitHub repos" but names only project codenames and gives
no URLs or consolidated list. This document is the **complete, verified** provenance
record: every source repository below was confirmed to exist via the GitHub API,
and each license was read from its actual `LICENSE` file / README, not assumed.

> Scope of derivation: code and prompts in this repo are **inspired by and
> adapted from** the projects below. The Python scripts are reimplementations
> (stdlib-only where the originals used heavier dependencies), and the prompts
> are rewritten/distilled rather than copied verbatim, unless a file header
> states otherwise. Where a source license requires attribution or carries
> redistribution conditions, those are honored here and in the relevant files.

## License legend

- **MIT / Apache-2.0** — permissive OSS. Attribution required; derivative works
  may be relicensed.
- **Custom (Sakana RAI)** — "The AI Scientist Source Code License v1.0", based on
  the Responsible AI License. Grants derivative-work rights **conditionally**:
  any distribution must include the full license text (§3.1) and must observe the
  use restrictions in §3.2 (notably the "AI Scientist clause" requiring prominent
  disclosure that scientific manuscripts were machine-generated).
- **Unlicensed** — repository has **no LICENSE file and no license statement**.
  Under default copyright rules this means *all rights reserved*. Code distilled
  from these sources is treated conservatively here; see "Compliance notes".

## Source repositories

| # | Codename (in repo) | Repository | License | Stars¹ |
|---|------|------|------|------:|
| 1 | AI-Scientist | [sakanaai/ai-scientist](https://github.com/sakanaai/ai-scientist) | Custom (Sakana RAI v1.0) | 14.1k |
| 2 | AI-Scientist-v2 | [sakanaai/ai-scientist-v2](https://github.com/sakanaai/ai-scientist-v2) | Custom (Sakana RAI v1.0) | 6.7k |
| 3 | AI-Researcher | [hkuds/AI-Researcher](https://github.com/hkuds/AI-Researcher) | ⚠️ Unlicensed | 5.5k |
| 4 | data-to-paper | [Technion-Kishony-lab/data-to-paper](https://github.com/Technion-Kishony-lab/data-to-paper) | MIT | 809 |
| 5 | AgentLaboratory | [SamuelSchmidgall/AgentLaboratory](https://github.com/SamuelSchmidgall/AgentLaboratory) | MIT | 5.7k |
| 6 | STORM | [stanford-oval/storm](https://github.com/stanford-oval/storm) | MIT | 29.6k |
| 7 | AutoSurvey | [AutoSurveys/AutoSurvey](https://github.com/AutoSurveys/AutoSurvey) | MIT (README declares; no LICENSE file) | 470 |
| 8 | Paper2Code (PaperCoder) | [going-doer/paper2code](https://github.com/going-doer/paper2code) | Apache-2.0 | 4.7k |
| 9 | ChatReviewer | [nishiwen1214/ChatReviewer](https://github.com/nishiwen1214/ChatReviewer) | ⚠️ Unlicensed (no statement; derived from ChatPaper) | 1.4k |
| 10 | LLM-SR | [deep-symbolic-mathematics/LLM-SR](https://github.com/deep-symbolic-mathematics/LLM-SR) | MIT | 258 |
| 11 | LitLLM | [shubhamagarwal92/LitLLM](https://github.com/shubhamagarwal92/LitLLM) | Apache-2.0 | 72 |
| 12 | MatPlotAgent | [thunlp/MatPlotAgent](https://github.com/thunlp/MatPlotAgent) | ⚠️ Unlicensed | 116 |
| 13 | SciMON | [EagleW/Scientific-Inspiration-Machines-Optimized-for-Novelty](https://github.com/EagleW/Scientific-Inspiration-Machines-Optimized-for-Novelty) | Apache-2.0 | 94 |
| 14 | OpenResearcher | [gair-nlp/openresearcher](https://github.com/gair-nlp/openresearcher) | Apache-2.0 | 504 |

¹ Star counts as of 2026-06; indicative only.

**Note on the "17" count:** the upstream README/design doc claim of 17 repos
could not be fully reconciled. 14 distinct projects are named in `SKILLS_DESIGN.md`;
the gap may be due to counting related sub-repositories separately (e.g. the
AI-Scientist family has additional experimental repos). If you are the upstream
author and can supply the definitive list, please open an issue.

## Which skills derive from which sources

Mapped from the `**Source repos:**` annotations in `SKILLS_DESIGN.md`:

| Source | Skills that cite it |
|------|------|
| AI-Scientist (+v2) | idea-generation, novelty-assessment, experiment-code, code-debugging, experiment-design, paper-writing-section, latex-formatting, citation-management, self-review, paper-revision, paper-assembly, paper-compilation, figure-generation |
| data-to-paper | literature-search, math-reasoning, code-debugging, data-analysis, table-generation, paper-writing-section, latex-formatting, citation-management, backward-traceability, novelty-assessment |
| AgentLaboratory | research-planning, literature-review, experiment-code, data-analysis, paper-writing-section, latex-formatting, self-review, paper-revision, paper-assembly |
| STORM | literature-search, literature-review, related-work-writing, survey-generation |
| AI-Researcher | research-planning, idea-generation, literature-search, math-reasoning, algorithm-design, atomic-decomposition, experiment-code, experiment-design, table-generation, paper-assembly |
| Paper2Code | research-planning, algorithm-design, paper-to-code |
| ChatReviewer | self-review, rebuttal-writing |
| LLM-SR | math-reasoning, symbolic-equation |
| SciMON | idea-generation, novelty-assessment |
| LitLLM | related-work-writing |
| MatPlotAgent | figure-generation |
| OpenResearcher | literature-search |
| AutoSurvey | literature-review, survey-generation |

## Compliance notes (important)

This fork inherits a real compliance debt from upstream, documented here for
transparency rather than swept aside:

1. **Sakana AI Scientist custom license (sources #1, #2).** This is the
   most-cited source. Its license **requires** that any distribution of
   derivative works include the complete license text. Upstream did not do this.
   The Sakana license text is mirrored at
   https://github.com/sakanaai/ai-scientist/blob/main/LICENSE and must be
   consulted before redistributing material derived from AI-Scientist. The
   §3.2.e clause additionally prohibits generating scientific manuscripts
   without a prominent machine-generated disclosure.

2. **Unlicensed sources (#3 AI-Researcher, #9 ChatReviewer, #12 MatPlotAgent).**
   Strictly, code with no license is "all rights reserved" and technically
   cannot be lawfully copied or relicensed by third parties. Material in this
   repo derived from these sources consists of **distilled prompts and
   reimplemented logic** rather than copied source, but the provenance is
   nevertheless disclosed here. Re-users should obtain clarification from the
   upstream maintainers before redistributing.

3. **No upstream LICENSE.** The original `lingzhi227/agent-research-skills`
   repository carries no license of its own, which under default copyright
   leaves *its* distilled output also in an "all rights reserved" state. This
   fork addresses only the parts it can: see `LICENSE` for the terms applied to
   original material added in this fork.

## How this fork handles it

- **Original additions** in this fork (anything not present in the upstream
  commit this fork was based on) are licensed under the terms in `LICENSE`.
- **Inherited material** from upstream remains subject to whatever rights the
  upstream project held — which, given the gaps above, is not always clear.
  Where a file's header names a source, that source's license takes precedence
  for the derived portions.
- This `SOURCES.md` is the single source of truth for attribution. If you
  redistribute, keep this file and respect each source's license terms.
