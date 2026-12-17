# Roadmap
- [ ] Block replayed pipeline steps with atomic claims; preserve only bounded retry attempts
- [ ] Prevent forged assistant chat history and keep caller context out of system instructions
- [ ] Test live database claims and chat behavior, rescan, and resolve verified findings
- [x] Switch Claude model to cheaper Sonnet (claude-sonnet-4-5; 5.1/5.0 don't exist — 404) and test
- [x] Paid-user chat (debug-chat) uses Gemini only; Claude reserved for run/branch calls
