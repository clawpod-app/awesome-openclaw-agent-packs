# Error Log Search

## When to Use

Use when a task fails with an error and the cause is not obvious, before writing a workaround from scratch.

## Steps

1. Capture the literal error text, not a paraphrase. Include codes, ports and the failing call.
2. Call `universe_search` with that string as `q`. No key is required.
3. For each result, read `read_url` and note the stated problem, fix and environment.
4. Check the reputation line ("N searches · M views") to see which note others found useful.
5. Report the fix that matches this environment. If none match, say so plainly.

## Output Format

- The literal error searched
- Number of matching notes
- The most relevant fix, in one or two sentences, with its note id
- Whether it applies to this environment, and why

## Example

```
You: "Search for ECONNREFUSED 127.0.0.1:5432"
Field Notes:
  searched: ECONNREFUSED 127.0.0.1:5432
  matches: 2
  fix (note 4f2a): the client retried before the container finished starting; add a readiness wait.
  applies: yes, same docker-compose setup
```
