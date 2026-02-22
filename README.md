# gitgym Prompts

This repo contains transcripts of the prompts used to create the [gitgym project](https://github.com/enerrio/gitgym). For a full walk through of how this project was made, check out the [Dispatch from the Frontier - Adventures in AI Engineering](https://enerrio.bearblog.dev/dispatch-frontier/) blog post.

## Transcripts
The `transcripts` folder contains conversations with Claude Code Opus 4.6 to generate specs and starting prompts. It's a simplified version of the transcript extracted from chat sessions using the [claude-code-transcripts](https://github.com/simonw/claude-code-transcripts?tab=readme-ov-file) tool. Below is a brief description of each transcript file and is listed in chronological order.

1. [Interview](transcripts/git-gym/interview/): Initial conversation with Opus 4.6 to flesh out project from idea to a high-level spec file.
2. [Implementation Plan](transcripts/git-gym/impl-plan/): Generating an implementation plan from the spec created in the interview phase.
3. [Check In](transcripts/git-gym/check-in/): Mid-way through the loop phase, I killed the `run_loop.sh` script and had Opus 4.6 check on the current status of the codebase and evaluate whether it's on track or needs adjustment. The result of this convo was that everything looks good, so the loop phase continued without any adjustements made.

## Generated Files

1. [specs/README.md](specs/README.md): Primary spec generated from interview conversation with Opus 4.6.
2. [specs/PLAN.md](specs/PLAN.md): Implementation plan generated from chat with Opus 4.6 following the initial interview.
3. [prompt.md](./prompt.md): Simple prompt that Opus generated and I made some edits to. This is the prompt that is given to Claude upon each loop of the `run_loop.sh` script.
4. [run_loop.sh](./run_loop.sh): Primary shell script that invokes Claude Code over loops. Has some extra stuff that is optional like the ability to switch to Codex instead of Claude Code, saving chat transcripts to log files, and early exiting if no forward progress is being made.
