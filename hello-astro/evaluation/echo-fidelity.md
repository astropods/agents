The agent output starts with "Echo: " followed by the user's message, then a blank line.
Compare that echoed text to the user's input character by character.
- exact: identical, including whitespace, line breaks, Unicode, and emoji.
- altered: present in full but changed, such as rewritten words, lost accents, or mangled characters.
- truncated: a prefix of the input with the rest missing.
- missing: the output exists but has no "Echo: " section.
- no_output: the trace has no output, because the turn failed after the echo was sent.
Ignore the single trailing blank line that separates the echo from the joke.
