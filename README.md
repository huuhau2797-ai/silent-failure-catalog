# Silent Failure Catalog

# It said success. The result was empty.

**The catalog of silent failures — tools that report success and produce wrong results.**

Loud failures are easy: an error, a crash, a stop. Silent failures are the killers — exit code 0, green checkmark, and a file that's empty, stale or subtly wrong. You find out three steps later, when the damage has already compounded.

Every principle here was written after a real task went wrong in a
working personal AI system, and kept only if it changed later
decisions. Battle-tested, not brainstormed. Nothing theoretical,
nothing decorative.

[Đọc bản tiếng Việt](README.vi.md)

## What's inside

- Failure modes where a tool reports success but the result is wrong or empty.
- The fresh-evidence check that catches each one.

Full content: [docs/principles.md](docs/principles.md).

## How to use it

Load the sheet before the task, not after. Apply its checkpoints
while working. Keep the principles that actually changed a decision —
those are the ones worth building your own system on.

Success is a claim. Verify the evidence.

## License

MIT. See [LICENSE](LICENSE).

*Battle-tested in a working personal AI system, where every
principle was written after a real task went wrong.*
