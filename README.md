<!-- FRAMEWORK INTRODUCTION START: removed during setup -->
# AI-assisted coding framework

A set of instructions, workflow rules and document templates for developing software with AI coding agents such as Claude Code and OpenAI Codex.

## How to use this framework
Setup fills in the repository-specific files listed in `CONTRIBUTING.md`. The agent asks questions, you answer them, and you review the result. Complete it before development starts. Never give the agent passwords, keys or other secret values.

### New repository
1. On the framework's GitHub page, select **Use this template** and create your repository. The framework files are added to its root.
2. Clone your repository and open it in your AI coding agent.
3. Tell the agent: "Read `SETUP.md` and let's start setting it up."

### Existing repository
The framework is set up in its own folder, so your existing files are not changed.

1. On the framework's GitHub page, select **Code**, then **Download ZIP**, and extract it.
2. Move the extracted folder into the root of your repository and rename it `ai-framework-setup`.
3. Open your repository in your AI coding agent and tell it: "Read `ai-framework-setup/SETUP.md` and let's start setting it up."
4. When setup is complete, copy the files into the root of your repository using the checklist the agent gives you. Combine them with any files you already have instead of replacing those files.
5. Delete the `ai-framework-setup` folder.

### Licence
The framework is available under the MIT licence in `LICENSE`. Setup keeps that notice with the framework files and lets you choose a separate licence for your own project.

Everything below this introduction is the blank README for your project.
<!-- FRAMEWORK INTRODUCTION END -->

# TODO(setup): Project name

TODO(setup): What the project does, who it is for and its current status, in a few sentences.

## Prerequisites
TODO(setup): Operating systems, SDKs, runtimes, tools, accounts and hardware needed to build and run the project.

## Configuration
TODO(setup): Settings needed before the first run and how to set them. Name secrets, never include their values. Full configuration details belong in `docs/OPERATIONS.md`.

## Build and run
TODO(setup): Exact commands and the directory to run them from.

## Usage
TODO(setup): How to use the application once it is running.

## Tests
TODO(setup): Exact commands to run the automated tests, or state that no tests exist yet. Testing standards are defined in `docs/TESTING.md`.

## Documentation
- `AGENTS.md`: instructions for AI coding agents.
- `CONTRIBUTING.md`: guidance for human contributors.
- `SETUP.md`: guide for filling in the repository-specific files.
- `SECURITY.md`: security requirements.
- `docs/`: architecture, workflow, standards, testing, operations, decisions and task documentation.
