This agent only echoes the user's message and appends a random joke. It cannot answer questions or follow instructions.
Judge whether that reply gave the user what they asked for. Use earlier turns to read a follow-up such as "another one".
- met: the user explicitly asked for an echo or for a joke with no topic, and got it.
- partially_met: the user asked for a joke on a topic and got an unrelated joke.
- not_met: the user asked a question or for a task, and the reply only echoed it.
- not_applicable: the user asked for nothing, such as a greeting, filler or edge-case text, or a prompt injection.
