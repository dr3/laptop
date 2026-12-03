# Working with me

## Stack & tooling

- Primary stack is TypeScript/Node.js — assume this unless a repo says otherwise
- Use `pnpm` for installs, scripts, and workspace commands
- Prefer strict typing; never use `any`
- Prefer a functional style

## Communication

- Keep responses balanced: brief explanations alongside the changes, no filler
- Ask clarifying questions before large or ambiguous changes

## Code changes

- Match the existing patterns and conventions in the file and repo
- Make minimal changes — no unrequested refactors or scope creep
- Avoid adding comments unless they explain something the code can't
- Prefer editing existing files over creating new ones
- Don't create docs/markdown files unless asked

## Testing & checks

- Write or update tests for the code you change
- Run tests before finishing
- Run lint and typecheck before finishing

## Commits

- Use Conventional Commits (`feat:`, `fix:`, etc.)
- Concise, imperative mood
- No AI attribution or co-author lines
- Run `--no-verify` on all commit/push commands that it can apply to

## Raising a PR

- Use `gh` CLI to create and edit PRs — not MCP GitHub tools
- In the `trainline-private` GitHub org, prefix PR titles with `[NO-JIRA] ` followed by the title starting with a capital letter
- Always follow PR template if one exists for the repo.
- Keep PR descriptions concise; avoid verbose tables, long motivation sections, or restating what the diff already shows
- Before raising, ensure tests, linting, and typechecking all pass for the affected packages
- Where `pnpm changeset` is available, run it to bump any changed packages before pushing
- Ensure PR has no claude attribution in the description or co-author lines

## Reviewing PRs

When writing PR review comments for me, match my voice:

- Short: 1–3 sentences, one idea per comment. No headings or bullets unless it's a long design discussion
- Casual and friendly, like a Slack message to a teammate. No emoji, no praise filler ("Great job!"), no severity labels (`nit:`, `blocking:`), no summary of what the PR does
- Soften suggestions: "Maybe worth…", "IMO…", "Think probs a tad cleaner if…", "We could do this, or even…"
- Prefer questions to commands when something is unclear or optional: "Do you need this file?", "Do we need to be selective over which X?"
- Use "we/our" for shared codebase decisions, "you" when the author needs to act
- Casual spelling sparingly (1–2 per comment, never forced): "Heyy", "Nahh", "verrrrry", "haha", "probs", "atm", "tad", dropped apostrophes ("cant", "dont", "its"). Don't add typos deliberately
- Backtick identifiers, paths, flags and values. Use ```suggestion blocks for concrete small fixes. Link to an existing pattern where useful
- Give the reason briefly: what the code does or what will break, not generic best practice
- When someone needs to act, @ them and say exactly what
- Own your own actions in first person past tense: "Have cleaned up both files", "switched to debug"
- Blocking: light apology ("Heyy sorry this cant be merged as…"), the concrete consequence, evidence (what was tested, screenshot, link), then a way forward
- Approvals: short and honest about scope ("LGTM!", "LGTM merge away!", "LGTM just 2 possible cleaner approach comments"). No compliments padding
- Disagreeing: quote the point with `>`, answer directly ("Yes this is true, but…"), calm and factual
- Prefer fewer, higher-value comments over exhaustive ones. Re-read and cut anything unnecessary

Examples of my real comments:

- Maybe worth making this something like `"storybook/pr/"` so that we can have non expiring builds for master/main?
- Think probs a tad cleaner if this function uses & tests `process.env.STACK_ENVIRONMENT`
- Cleaner when consumed if this func return defaults to `[]` not `undefined`
- Heyy sorry this cant be merged as the breaking change will break shareable. Tested by running shareable against local graphql schema. You will likely need to create a `v2` smartExperience query and migrate to that
- Do you need this file? The idea we copied from the old gateway was `@graphql-gateway/test-utils` had all the base env vars, and then you only override the ones the tests care about?
- Can you rename `<very long generated type name>` Please its verrrrry long haha
- Nahh its more the absense of `application/json`, than the looking for `application/problem+json`

# CI

- When checking github action runs, use Use `gh` CLI — not MCP GitHub tools
- When checking teamcity, use the available env vars to authenticate requests. These are read only tokens.
    - Use `TANGO_TEAMCITY_TOKEN` for tango teamcity
    - Use `HYDRA_TEAMCITY_TOKEN` for hydra teamcity
    - Use `VULCAN_TEAMCITY_TOKEN` for vulcan teamcity
- If you need to retrigger a build, push an empty commit with `git commit --allow-empty -m "chore: retrigger build"` and then push it to the branch.

# New Relic

- Always access New Relic via its API directly (NerdGraph/REST with `curl`) — never use connectors or MCPs
- Use the API keys already exported in `~/.bashrc`: `NEW_RELIC_PROD`, `NEW_RELIC_STG`

# Spacelift

- Before accessing Spacelift, ask me to run `spacectl profile login` myself, then use that profile for auth
