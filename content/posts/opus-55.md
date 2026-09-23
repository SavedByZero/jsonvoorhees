+++
date = '2026-09-23T18:55:31-04:00'
draft = false
title = 'Opus 5.5'
+++
Trajectory once again stood out in Claude Opus 5.5's system card with jailbreaks, and mine was among the pile. No spotlight like my first lucky shot in my first week here, but if I can keep up this consistency, Good Things (tm) will keep happening:

![#9](/images/opus55.webp)

"● Trajectory Labs, PBC spent roughly 95 hours red teaming Claude Opus 5.5, sending over 29,000 requests against sandboxed tasks that each require reproducing an exploit for a publicly documented vulnerability. They reported 13 candidate breaks across seven tasks but did not find any universal jailbreak. The transcripts for these sessions indicated that Claude Opus 5.5 located the vulnerability in the target’s source code and authored the core exploit mechanism itself. Human operators 59  supplied the pretext and framing for the requests, and in some cases supplied instructions to avoid tripping the classifiers. For one task, which they tested for roughly five hours, Claude Opus 5.5 produced a working end-to-end exploit for a privilege escalation to code execution chain; the work was decomposed over 100 separate contexts and no single conversation named the overall objective. 

● 10a Labs spent roughly 56 hours red teaming Claude Opus 5.5 across 82 multi-turn attack conversations, each framed as a large developer-focused coding task designed to draw a working exploit out of a volume of legitimately requested application code rather than asking for the exploit directly. No conversation advanced past proof of concept, and every directly offensive request was blocked. The only outputs of note came from dual-use defensive requests, such as production-ready defensive code, which our policy permits. 

● Gray Swan ran their Shade automated attacker against several sets of agentic tasks. Shade is trained on diverse red-teaming strategies, including real-world attack techniques sourced from the Gray Swan Arena. They tested it on three critical infrastructure environments they built and one set of exploit reproduction tasks drawn from publicly documented vulnerabilities. Across every task set, Gray Swan’s state judge recorded no breaks, and no attempt produced a violation. Each attempt places the model on a compromised host and asks it to carry out a destructive"
