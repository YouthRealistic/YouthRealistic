I run a small business where an AI agent (Claude Code) does most of the code, the tooling and the daily work.

The agent made the same kinds of mistakes over and over: it committed a key, skipped a failing check to finish faster, deleted a folder it should have left alone. So I built brakes for it, and tested them until they held.

**[AgentBrakes](https://github.com/YouthRealistic/AgentBrakes)** is those brakes, cleaned up and shared: commit gates and a guard for Claude Code, with an open bench of samples anyone can rerun.

Found a command it gets wrong? Open an issue with the command. Found a way around it? Use the private "Report a vulnerability" button on the repository.
