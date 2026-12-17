After the echo, the agent output should contain "Here's a joke: " followed by a joke from an external joke API.
- joke: the text after "Here's a joke: " reads as a joke or one-liner.
- placeholder: the text is "undefined ... undefined" or otherwise not a joke. This means the joke API returned an error, but the turn still completed.
- missing: the output has no "Here's a joke: " section, or the turn ended with an error.
Use the steps to confirm: a failed GET step supports placeholder or missing.
