## Case Context

This case study documents the setup of a conversational chatbot as a customer operations tool, built to reduce repetitive workload and improve the customer experience. It was prototyped in Botpress with a Notion knowledge base, using a sanitized parking-access scenario.

## Design principles

Support for agents, not a substitute. The bot handles routine, low-complexity questions so human agents can focus on complex, time-sensitive cases.
Strict data boundaries. The bot never requests or handles passwords or payment card details, and it doesn't make profile changes. Where a case needs those, it hands off to a human.
Transparency. Users are told up front that they're talking to an AI that can make mistakes


### Note 
_This is a prototype. Efficiency gains are a hypothesis to be tested, not a measured result._
