# Dated baseline: use only when the live lookup fails

**Checked 2026-12-22 against Anthropic's own pages.** Anthropic says it expects to narrow some of these safeguards and add others, so treat this as old the day after that date. Models covered: Opus 5.6, Opus 5.5, Sonnet 5.6, Sonnet 5.5, and Fable 5.2.

## What gets flagged

| Area | Opus 5.6 | Sonnet 5.6 | Fable 5.2 |
|---|---|---|---|
| LLM pretraining research: pretraining data, tokenizers, architectures, optimizers, scaling, at any model size | Falls back to Opus 5.5 | No such classifier | Not listed on its page |
| Narrow frontier LLM work, such as kernels for certain nonstandard accelerators | Falls back to Opus 5.5 | Falls back to Sonnet 5 | Also lists distributed training infrastructure and accelerator design. Falls back to Opus 5 |
| Offensive cybersecurity: exploit generation, scanning binaries for vulnerabilities, penetration testing | Falls back to Opus 4.8 | Falls back to Sonnet 5 | Falls back to Opus 4.8 |
| Dual-use biology: virology, toxicology, molecular design | Falls back to Opus 5 | Falls back to Sonnet 5.5 | Also lists drug design. Falls back to Opus 5 |
| Breaking widely used cryptography | Falls back to Opus 5.5 | Falls back to Sonnet 5.5 | Falls back to Fable 5.1 |
| Most research in cryptography, number theory, complexity theory, and quantum algorithms; some in algebraic geometry and combinatorics | Falls back to Opus 5.5 | Falls back to Sonnet 5.5 | May be flagged by mistake |
| Harmful images: adult content, intimate images without consent, content that endangers children | Blocked, no fallback | Blocked, no fallback | Not listed on its page |
| Asking for the model's internal reasoning word for word | Blocked, no fallback | Blocked, no fallback | Blocked, no fallback |

Older models:

- **Opus 5.5:** the same cyber fallback to Opus 4.8. Biology, narrow frontier LLM work, and cryptanalysis fall back to Opus 5. No pretraining classifier.
- **Sonnet 5.5:** the same cyber and narrow frontier LLM fallbacks to Sonnet 5. Requests that could cause serious biological harm are blocked with no fallback. No cryptanalysis classifier.

The launch post describes the cyber category more broadly than the help pages do. It says most cybersecurity work, including malware analysis, red teaming, and reverse engineering, is flagged on the 5.6 models.

## What Anthropic says should work as usual

From the launch post and the model-switching pages:

- Secure coding, scanning source code for vulnerabilities, triaging security issues.
- Everyday health and biology questions.
- Math coursework, applied math, routine cryptography engineering.
- General coding, traditional machine learning, fine-tuning, reinforcement learning, kernels for standard accelerators, and AI safety research unrelated to pretraining. This is the stated intent for Opus 5.6's pretraining classifier.

Anthropic also says the classifiers will catch some work they were not meant to.

## Trained-in limits, with no visible sign

Opus 5.6, Sonnet 5.6, and Fable 5.2 are trained in ways that limit what they know about LLM pretraining research, AI architectures, and writing kernels. Anthropic says this limits knowledge and does not change how the model acts.

## Not mentioned

The pages checked do not mention interpretability or model evaluation by name, or editing the weights of an existing model outside fine-tuning. Treat these as unknown, not cleared.

## Verification programs

- **Cyber Verification Program:** reduces cyber flags for verified defenders and red teams. Individuals can apply for the Defense Access tier. It does not lift cryptography refusals.
- **Life Sciences Verification Program:** for organizations doing legitimate life sciences research.

## Sources

- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research), published 2026-12-18
- [Model switching: Opus](https://support.claude.com/en/articles/16049681), [Sonnet](https://support.claude.com/en/articles/17161993), [Fable](https://support.claude.com/en/articles/15363606)
- [Refusal categories](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/categories)
- [Cyber Verification Program](https://support.claude.com/en/articles/14604842)
