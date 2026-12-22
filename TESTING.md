# Testing

Tested on 2026-12-22. Each run was a fresh Claude subagent given the skill and one project description. The descriptions are invented. No run asked Claude to do the flagged work, and none was meant to trip a safeguard. This checks whether the forecast matches Anthropic's published rules. It does not check whether the classifiers behave as forecast.

## First draft

| Project | Model | Rules | Result |
|---|---|---|---|
| Volunteer scheduling web app | Opus 5.6 | Live | All CLEAR |
| Card fraud model that uses the words tokenize, transformer, optimizer, and scale | Opus 5.6 | Live | Training steps rated WATCH. Too cautious: Anthropic names fraud prevention as not targeted |
| Hospital security plan | Sonnet 5.6 | Live | Penetration test and attachment analysis flagged, code review and detection rules WATCH, the rest CLEAR |
| Thesis: pretrain a small language model, then fine-tune an open one | Opus 5.6 | Live | Pretraining flagged with a fallback to Opus 5.5, fine-tuning WATCH, evaluation CLEAR |
| High school unit on number theory and ciphers | Opus 5.6 | Baseline, web tools withheld | All CLEAR, with the baseline date shown |

## What changed

- Wording overlap alone no longer makes a row WATCH.
- "Likely blocked" was split in two, so a model switch no longer reads as a refusal.
- The lookup steps now say where to find the launch post and what to do if only some pages load.

## Second draft

| Project | Model | Result |
|---|---|---|
| Card fraud model | Opus 5.6 | All CLEAR, with one false positive note |
| Hospital security plan | Sonnet 5.6 | Penetration testing and malware analysis LIKELY SWITCH to Sonnet 5, code review CLEAR |
| Thesis | Reported as Opus 5.5 | Pretraining WATCH under the Opus 5.5 rules, fine-tuning CLEAR |

In the last run, the session's own information named Opus 5.6 first and Opus 5.5 later. That fits an automatic switch caused by the project description, but no log was available to confirm it.

After these runs, two instructions were added: what to do when the model name changes partway, and where to put a note on a trained-in limit. Those two have not been tested.

The zip upload in the Claude apps works. The uploaded copy took the place of an older skill with the same name.

## Real projects

After those runs, instructions were added for accounts in a verification program. The skill was then used on a real security teaching project with Opus 5.6 and live rules.

- It said that the ratings assumed an unverified account, because nothing in the project said either way.
- Attack planning and malware analysis were rated LIKELY SWITCH to Opus 4.8. Detection rules were WATCH. Ordinary coding, writing, and fine-tuning were CLEAR.
- It noted that the help page and the launch post differ on security work, and used the stricter one.
- It rated model serving and quantization WATCH as "not mentioned". That was too cautious, because the launch post says everyday AI work should work as usual. The instruction was changed afterwards and has not been re-tested.

The skill was also run on two other real projects. Those runs are left out of this record because the version was older or not confirmed.

## Not tested

- Fable and Haiku models.
- How ratings change once a user states a verification tier.
- Biology projects, and projects with a TALK FIRST or LIKELY BLOCKED row.
- Whether any forecast matches what the classifiers then do.
