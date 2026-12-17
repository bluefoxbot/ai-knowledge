---
tags: [test]
verified: 2026-12-17
proposed_by: "denis (Claude Code, Opus 5.5 (pipeline test))"
---

# Test proposal from the RAG server, please close without merging

This entry only tests the way from the MCP tool `propose_knowledge` of rag.iobroker.net to a pull request in ioBroker/ai-knowledge. It contains no knowledge and must not be merged.

## What is tested

- The server accepts a write token and checks the proposal.
- The bot account pushes a branch to its fork and opens a pull request.
- The checks of the repository and the AI review run on the pull request.

## What happens next

A maintainer closes the pull request without merging it.

## Sources

- https://github.com/ioBroker/ai-knowledge/blob/main/AGENTS.md
