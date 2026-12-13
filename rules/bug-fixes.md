---
paths:
  - "**/*"
---

# Bug Fixes

Evaluate a bug report critically before fixing it, then keep the fix as small as the problem. The aim is changes that are necessary, each one simple.

This covers reported bugs and defects found while doing other work.

## Is the change necessary

Answer these before changing code. One sentence each is enough for a simple bug.

- Reproduce: a failing test, or a command and its output, that shows the problem on the main branch. Keep the test for the pull request.
- Harm: what a user or caller loses because of it. Wrong output, lost data, a crash, a hang, a security exposure and a broken documented requirement are harm. Quote the requirement when there is one.
- Real world: who hits this, and with what client, input or sequence of events. A case a real caller produces outweighs one only a test can construct.
- Peers: when the behavior is one comparable projects share, what they do. A case none of them handle is evidence it doesn't need handling here.
- Do nothing: what happens if nothing changes, and who would notice.

Then recommend one of three: fix it, fix a smaller part of it, or leave it. Give the answers as the reason. The answers decide the recommendation, and the person who owns the report makes the call.

## Harm and mechanism

A mechanism is how the code behaves: an unclean internal state, a noisy log line, a code path nobody expected. Harm is what someone outside the code loses because of it. Reproducing the mechanism shows the report is accurate. Reproducing the harm shows a fix is needed. When the mechanism reproduces and the harm doesn't, report it that way.

## Shape of the fix

Once a fix is decided, write the smallest one that removes the harm.

- Start with what can be removed or reused. Extend an existing helper, type or pattern before adding a new one.
- Fix the reported case and the cases that share its cause. Every other branch the fix adds needs a real caller that reaches it.
- When review or testing raises a new edge case, put it through the questions above before writing code for it.
- Grow the change only when a test shows the smaller one leaves the harm in place, and name that test.

## Reporting

Put the answers in the pull request description. For each claim about the fix, say whether it was proven, and by which test or command, or inferred.

## Why

Every change costs a review, adds code to maintain and can break behavior that worked. A fix earns that cost by removing harm someone actually meets.
