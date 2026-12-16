# Setup Guide

This guide fills in the parts of the framework that are specific to your repository. Your AI coding agent asks the questions, you answer them, and the agent updates the files for you to review.

## For you

### Start
Open your repository in your AI coding agent and say:

- **New repository:** "Read `SETUP.md` and let's start setting it up."
- **Existing repository:** "Read `ai-framework-setup/SETUP.md` and let's start setting it up."

How to add the framework to your repository is explained in the framework's `README.md`.

### Answer
There are 11 short topics. For each one you pick from options or describe something in your own words. You can type or dictate, and rough answers are fine.

You can also say:

| Say | What happens |
|---|---|
| "Show me an example" | The agent shows what a good answer looks like. |
| "Use the default" | The framework's suggested value is kept. |
| "Not applicable" | It is recorded, with a short reason. |
| "Don't know yet" | The item stays marked as missing. Agents will ask for it when a task needs it. |
| "Go back to question 12" | You change an earlier answer. |
| "Let's stop here" | Your answers so far are saved. Say "Continue the setup" later. |

**Never say or type passwords, keys, tokens or other secret values.** Only the names of secrets are needed.

### Finish
The agent shows you the completed files and lists anything still missing. Nothing is final until you confirm it. For an existing repository, you then copy the files into place using a checklist.

---

## For the agent

Follow these instructions in order. First read `AGENTS.md`, `CONTRIBUTING.md` and `docs/REPOSITORY_CONFIG.md` from the same folder as this guide. The Repository setup section of `AGENTS.md` defines what you are authorised to do.

### Step 1 - Identify the route
The framework folder is the folder containing this guide. Paths in this guide and in the framework documents are relative to it.

- **New repository route:** the framework folder is the repository root. Use this route also when the framework files have already been placed in the root of a repository that contains code.
- **Existing repository route:** the framework folder is inside another repository. Read the rest of the repository, but create and change files only inside the framework folder. Never move, overwrite or delete existing files.

Tell the user which repository and route you identified. If the setup status is already `Completed`, do not repeat the setup. Follow the After setup section instead.

### Step 2 - Prepare
1. Inspect Git status. On the existing repository route, the untracked framework folder is expected. If there are other uncommitted changes, stop and ask the user how to proceed.
2. Detect the default branch and ask the user to confirm it.
3. Create the `chore/repository-setup` branch from it, or continue on that branch if setup was already started.

Do not commit or push at any point unless the user explicitly authorises it.

### Step 3 - Detect what you can
If the repository contains code or documentation, look for answers before asking. Useful sources include project and package files, folder structure, existing documentation, CI configuration, existing agent instructions and recent Git history.

- Record where each fact came from, so that you can show it to the user.
- Do not open files that may contain secrets, such as `.env` files. Use only their names.
- Do not install dependencies, run the application or connect to external services.
- Code shows what the system does, not what it should do. Never record a business rule without the user's confirmation.
- Where suitable documentation already exists, refer to it instead of copying it.
- Record problems you notice, such as a committed secret file, for the final report. Do not fix them during setup.

### Step 4 - Ask the questions
Ask every question, one topic at a time and in order. Do not show the whole list at once.

**Present questions**
- Start each topic with its name and progress, for example "Topic 3 of 11: Approvals".
- Questions marked **Choose** have options. If your tool can show interactive prompts, such as buttons, radio buttons, checkboxes or input boxes, use them. Otherwise show a short numbered list that the user can answer with a number.
- Always allow an answer that is not listed, "Not applicable" and "Don't know yet".
- Questions marked **Describe** need the user's own words. Ask for them in chat or in an input box. Where you detected likely answers, offer those as options to confirm or correct.
- Show a short example with each **Describe** question. Use the matching `EXAMPLE ONLY` comment in the target file, and say that it is only an example. Where the file has none, use the example given with the question.
- Where the target file contains a default, show it and offer it as an option.
- If your tool limits the number of questions or options in one prompt, split the topic into several prompts.
- Skip a question only if an earlier answer already settles it, and say so.

**Handle answers**
- If an answer is unclear, incomplete or contradicts an earlier answer, ask a short follow-up question. Do not guess.
- Dictation can mishear names, numbers and commands. Before moving on, show a short summary of the topic with those items exactly as you will record them.
- If the user gives a secret value, do not record or repeat it. Tell them that it should be replaced, because it has been shared.

**Save after each topic**
- Update the target files after each topic, so that progress is not lost.
- Write clear, concise text based on the user's answers. Correct obvious speech errors, but do not add facts.
- Replace the `TODO(setup)` or `Not configured` marker only when there is an answer. For "Don't know yet", leave the marker.
- For "Not applicable", record `Not applicable` with a short reason. Where nothing exists yet, for example in a project with no code, record `None yet`.
- Remove the `EXAMPLE ONLY` comment from a section once the section is filled in or marked `Not applicable`.

When continuing an interrupted setup, list the items that are still missing and ask the user which topic to continue from.

## Questions

### Topic 1 - Project
Target: `README.md`

1. **Describe:** What is the project called?
2. **Describe:** What does it do, who is it for, and what stage is it at? *Example: "A web shop for a local bakery. Customers order online and staff manage the orders. It is in early development."*
3. **Describe:** How is it used once it is running? *Example: "Customers use the website. Staff sign in to an admin page."*

### Topic 2 - Source control and release
Target: `docs/REPOSITORY_CONFIG.md`, Source control and release

4. **Choose:** Which branch should new work start from, and which branch should pull requests go into? *Options: the confirmed default branch for both; different branches.*
5. **Choose:** Is there a separate branch for production releases? *Options: no; yes, and its name.*
6. **Choose:** Where are tasks tracked? *Options: GitHub Issues; Jira; Azure DevOps; no tracker, number tasks 001, 002 and so on.* If a tracker is used, ask what a task identifier looks like.
7. **Choose:** How should branches, commits and pull requests be named? *Options: the defaults; the convention already used in the repository; something else.*
8. **Choose:** How should pull requests be merged? *Options: merge commit; squash; rebase.*
9. **Choose:** Who carries out merges? *Options: `Human only`; `AI-assisted`.* Explain that `AI-assisted` still needs explicit approval for each merge.
10. **Choose:** Who carries out releases? *Options: `Human only`; `AI-assisted`; `Not applicable`, there is no release process.* Explain that `AI-assisted` still needs explicit approval for each release.
11. **Choose:** Should a changelog be kept? *Options: yes, in `CHANGELOG.md`; no.* If no, record `Not maintained` and remove the blank `CHANGELOG.md` from the framework folder.
12. **Choose:** Which date format should documents use? *Options: YYYY-MM-DD; another format.*

### Topic 3 - Approvals
Target: `docs/REPOSITORY_CONFIG.md`, Approval authorities

13. **Describe:** Who is the repository owner? A name, role or GitHub username is enough. *Example: "Alex Smith, GitHub username alexsmith."*
14. **Choose:** Does the owner approve everything, or does someone else approve some decisions? *Options: the owner approves everything; others approve some decisions.* For others, go through the decisions in the Approvers table.

### Topic 4 - Technology and architecture
Target: `docs/ARCHITECTURE.md`

For a project with no code, ask only about what has been decided.

15. **Describe:** What are the main parts of the system, and how do they work together?
16. **Describe:** Which languages, frameworks, databases and significant libraries are used, and which versions?
17. **Describe:** What are the main folders, and what does each contain?
18. **Describe:** What is each main component responsible for?
19. **Describe:** Which external services or devices does it connect to, and what data is exchanged?
20. **Describe:** Does anything else depend on this project, for example on its API, shared library or file format?
21. **Describe:** Are there rules about how the code must be organised, for example which parts may use which?
22. **Describe:** Are there known technical limitations or problems that future work should take into account?

### Topic 5 - Running the project
Target: `README.md`

23. **Describe:** What must be installed or available before someone can run the project? *Example: "Windows or macOS, Node.js 24 and Docker."*
24. **Describe:** Which commands build and run it, and from which folder? *Example: "`npm install`, then `npm run dev`, from the repository root."*

### Topic 6 - Testing
Targets: `README.md`, Tests, and `docs/REPOSITORY_CONFIG.md`, Testing

25. **Describe:** Are there automated tests, and which command runs them? *Example: "Yes, `npm test` from the repository root."*
26. **Choose:** Which test coverage targets should be used? *Options: the defaults; other targets; no targets.* For a project with existing tests, suggest targets that are realistic for its current coverage, if known.
27. **Choose:** Should coverage below a set level block a change? *Options: no, the targets are only a guide; yes, and the minimum level.*

### Topic 7 - Business terms and rules
Target: `docs/DOMAIN.md`

28. **Describe:** Which words have a specific meaning in this project, and what do they mean?
29. **Describe:** What must always be true, and what must never happen? Help the user by asking about limits, calculations, permissions, and what can or cannot be changed or cancelled. Record one rule per row.
30. **Choose:** For each rule, what makes sure that it is followed? *Options: code; database; a manual process; nothing yet.*

### Topic 8 - Project conventions
Target: `docs/REPOSITORY_CONFIG.md`, Repository conventions

31. **Describe:** Are there project-specific rules that people and agents must follow? If the repository already has agent instructions, contributing rules or a coding guide, list the project-specific rules found there and ask which to keep. If a rule conflicts with a framework document, show both and let the user decide. Do not record a rule that weakens the framework documents. Explain that changing a framework document is a separate decision.

### Topic 9 - Operations
Target: `docs/OPERATIONS.md`

32. **Choose:** Where does the project run? Select all that apply. *Options: local computers; a test environment; production; somewhere else.* For each one, ask what it is for and how to recognise it.
33. **Describe:** Which settings does it need? Ask for the name, purpose and location of each, whether it is required and whether it is secret. Put the settings needed before the first run in the Configuration section of `README.md`, and full details in `docs/OPERATIONS.md`.
34. **Describe:** Which files or data does it create or store, where, and for how long?
35. **Describe:** How is it released and deployed? Skip if question 10 was `Not applicable`, and record that there is no release process.
36. **Describe:** Does it use a database, and how are changes to its structure made?
37. **Describe:** How do you know that it is working? Ask about logs, health checks and alerts, and whether logs can contain sensitive information.
38. **Describe:** What can go wrong, and how do you recover? Ask about backups.
39. **Describe:** How do you return to the previous version if a change causes problems?
40. **Describe:** Does it use services that cost money or have usage limits?

### Topic 10 - Security
Target: `docs/REPOSITORY_CONFIG.md`, Security

41. **Choose:** In which environments may agents work? Select all that apply. *Options: local computers only; the other environments from question 32.* Explain that production always needs explicit approval. Also ask how an agent can check which environment it is using without seeing secrets.
42. **Choose:** Where are secrets kept? Select all that apply. *Options: environment variables; a local `.env` file that is not committed; a secret manager; there are no secrets.* Also ask for the names of the secrets and of any files that contain them.
43. **Choose:** What sensitive data does the project handle? Select all that apply. *Options: none; personal data; customer data; payment data; confidential business data.* Ask what agents must not read, print or commit.
44. **Choose:** Do any laws, contracts or standards apply? *Options: none known; data protection law, such as GDPR; others.*
45. **Choose:** Which external services, AI providers and tools may be used with this repository? Select all that apply. Offer the agent being used now and the services from question 19.
46. **Choose:** Where may packages be installed from? Offer the public sources used by the project's technologies, such as nuget.org or npmjs.com.
47. **Choose:** Which security checks should be run locally? Offer suitable commands for the project's technologies, such as `npm audit`. Do not install new tools during setup.
48. **Choose:** Are there automatic security checks on pull requests or before a release? *Options: none; on pull requests; before a release; both.* Ask what they are.
49. **Describe:** Who should be told about a security problem, and how?

### Topic 11 - Licence and files to keep out of Git
Targets: `LICENSE` and `.gitignore`

50. **Choose:** Which technology sections of `.gitignore` should be kept? Select all that apply. Suggest the ones that match question 16.
51. **Describe:** Are there other files that must never be committed? Suggest any from questions 34, 42 and 43.
52. **Choose:** Which licence should this project have? *Options: keep the project's existing licence, if it has one; no licence for now; MIT; another licence.* Explain that without a licence, other people have no clear permission to reuse the project. Do not give legal advice. If the user is unsure, record no licence.

The framework has its own MIT licence, which must stay with the framework files but does not decide the licence of the project. If `docs/FRAMEWORK_LICENSE` does not exist yet, move the framework's `LICENSE` there without changing its text. Then, if the user chose a new licence, ask for the copyright holder and year and create `LICENSE` from the official licence text. If you cannot obtain the official text, ask the user to add the licence on GitHub. Never change a licence that the project already has.

## Review and finish

### Step 5 - Check the files
1. Remove the framework introduction from `README.md`.
2. Confirm that no tracked source file is ignored. From the repository root, run `git ls-files -c -i -X <framework folder>/.gitignore`, which lists tracked files that the rules would ignore. Also check that untracked source folders are not ignored.
3. Confirm that names, commands, branches and environments agree across all files.
4. Confirm that no secret values were recorded.
5. List the remaining `TODO(setup)` and `Not configured` markers, and any defaults the user did not confirm.

`EXAMPLE ONLY` comments stay in `docs/templates/` and in sections that are not filled in.

### Step 6 - Ask for confirmation
Present:
- A short summary of each file, and where to open it.
- Items that are still missing, and which activities they will hold up.
- Facts you detected that the user has not confirmed.
- Problems you noticed but did not fix.

Make any corrections and present them again. When the user explicitly confirms the files, set the setup status in `docs/REPOSITORY_CONFIG.md` to `Completed`.

### Step 7 - Finish
**New repository route:** ask whether the user wants you to commit the setup. Commit, push or create a pull request only as explicitly authorised.

**Existing repository route:** the user copies the files. Prepare a checklist for them:

1. Compare every file in the framework folder with the repository. Ignore differences in upper and lower case, and check alternative locations, such as `SECURITY.md` in `.github/` or `docs/`.
2. List each file with one action:

| Situation | Action |
|---|---|
| The file does not exist in the repository | Copy it. |
| `README.md` or `CHANGELOG.md` exists | Keep the existing file. List any sections worth adding. |
| `.gitignore` exists | Keep the existing file. List the exact lines to add. |
| `AGENTS.md` or `CLAUDE.md` exists | Replace it with the framework version once its project-specific rules are recorded under Repository conventions. List anything that would be lost. |
| Any other file exists | Explain the important differences and recommend which version to keep or how to combine them. The user decides. |
| `LICENSE` exists | Keep the existing file. Copy `docs/FRAMEWORK_LICENSE` as a separate file. |
| `.gitattributes` | Do not copy it by default. Its line-ending rule can make many unrelated files appear changed. |

3. Remind the user that names starting with a dot, such as `.github`, may be hidden on their computer.
4. Wait for the user to confirm that they have copied the files. Then check that every listed file is in place and that the paths used in the documents exist.
5. Ask the user to delete the framework folder.
6. Ask whether the user wants you to commit the result. Commit, push or create a pull request only as explicitly authorised.

Tell the user that the new rules apply to tasks started after the setup is merged. Work already in progress can finish under the previous process.

**Both routes:** remind the user that GitHub branch rules are not part of the framework files and are not copied by a template. Recommend a ruleset for the default branch that blocks deletion and force pushes and requires a pull request. If only one person approves changes, the number of required approvals must be 0, because GitHub does not let people approve their own pull requests. Private repositories may need a paid GitHub plan. Do not change GitHub settings unless the user explicitly authorises it.

## After setup
This guide stays in the repository so that you can return to it. To fill in something you skipped or change an answer, say for example: "Ask me setup question 29 again."

The setup exception in `AGENTS.md` ends when the setup status is `Completed`. From then on, changes follow `docs/WORKFLOW.md`, including the required approvals.
