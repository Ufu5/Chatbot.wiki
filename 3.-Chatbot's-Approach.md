
### Triage strategy
"ask first, prescribe second"

The bot asks a short diagnostic question before offering any steps:

_Which access method is the user using?_
_What issue or error are they seeing?_

This avoids dumping a long, generic list of instructions and keeps answers relevant to the user's actual situation.

### Urgent gate priority

When a user is in a vehicle at a gate, especially when exiting, the bot changes its behavior:

It prioritizes immediate backup options first (such as an app remote or a keypad code, if available).
It moves quickly to human handoff rather than running slower checks.
Persona and guardrails
Opens with a simple greeting.
Discloses that it is an AI feature that can make mistakes.
Grounds answers in retrieved knowledge base content.
Never asks for passwords or payment card details.
Does not alter profiles; it explains how users can do so themselves or routes them to an administrator.