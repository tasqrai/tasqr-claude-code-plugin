# Working out what a Claude Code session cost

Claude Code writes every response's token counts to the session's transcripts. Add them up, then price them. Other clients may not show usage at all; there, leave `cost` out unless the user gives you the number.

**1. Find the transcripts.** The main one is `~/.claude/projects/<project>/<session-id>.jsonl`. Subagents have their own, in `<session-id>/subagents/` beside it. If you don't know your session id, the main transcript is usually the most recently changed `.jsonl` in the project's folder. Another session may be running there, so check that it holds this conversation.

**2. Count tokens, each message once.** One message fills several lines, each repeating its usage, so adding up lines counts it several times over. This script counts each message id once:

```python
import collections, glob, json, os, sys

main = sys.argv[1]  # ~/.claude/projects/<project>/<session>.jsonl
files = [main] + glob.glob(os.path.splitext(main)[0] + "/subagents/**/*.jsonl", recursive=True)
messages = {}
for path in files:
    for line in open(path):
        try:
            message = json.loads(line).get("message")
        except ValueError:
            continue  # a line still being written
        if not isinstance(message, dict) or message.get("model") == "<synthetic>":
            continue  # Claude Code's own notices, not a model's
        if message.get("usage"):
            messages[message["id"]] = message  # a message fills several lines: keep the last

totals = collections.defaultdict(collections.Counter)
for message in messages.values():
    usage, by_model = message["usage"], totals[message["model"]]
    written = usage.get("cache_creation_input_tokens") or 0
    hour = (usage.get("cache_creation") or {}).get("ephemeral_1h_input_tokens") or 0
    by_model["input"] += usage.get("input_tokens") or 0
    by_model["output"] += usage.get("output_tokens") or 0
    by_model["cache_read"] += usage.get("cache_read_input_tokens") or 0
    by_model["cache_write_5m"] += written - hour
    by_model["cache_write_1h"] += hour
print(json.dumps(totals, indent=2))
```

**3. Price them** at the provider's current list prices, per model. Look the prices up; don't use remembered ones. Input, output, cache reads, 5-minute cache writes and 1-hour cache writes each have their own price.

**4. Take out other tasks' work.** The script totals the whole session. If this session already recorded a cost on another task, subtract that amount and its tokens. If it is closing several tasks at once, split the total between them.

**5. Record it** when you close the task. If other sessions already recorded a cost on this one, add theirs to yours: a new cost replaces the old one. Add the two kinds of cache write together for `tokens`:

```python
cost = {
    "amount": 4.18,
    "currency": "USD",
    "estimated": True,  # list prices, not a bill
    "tokens": {"claude-opus-5-6": {"input": 1200, "output": 31000, "cache_write": 210000, "cache_read": 3900000}},
    "session_ids": ["0b7c6a52-6f0e-4b8e-9a53-3f1f8f0f7a11"],  # the id only, never the path
}
```

The total runs up to the moment you count, so the closing messages aren't in it. That's fine for an estimate.

If the organization's currency isn't the one the prices are in, convert only with a current exchange rate you have looked up. Otherwise leave `cost` out and put the figure in the closing note.
