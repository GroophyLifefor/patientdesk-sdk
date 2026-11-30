# AGENTS.md

Guide for coding agents working on `patientdesk-sdk`. It covers the path from a
`docs-drift` issue to a pull request that is ready to merge. Merging, tagging and
publishing belong to the maintainer and are described in [RELEASE.md](RELEASE.md).

## Ground rules

- **Ask before you act.** Do not write, commit, push or open a PR without the
  maintainer's approval. Approval for one step does not cover the next.
- **Resolve open questions first.** When a choice is not settled by the issue or
  the code, stop and ask one concrete question. Present a plan only when it has
  no open questions left.
- **No claims without proof.** Say "works" or "passes" only with the output of a
  command you ran. Name what you did not verify, such as the live API.
- **Never merge, tag or publish** on your own. A tag push publishes to npm, and
  an npm version cannot be published twice.

## 1. Read the issue

`.github/workflows/docwatch.yml` opens an issue labelled `docs-drift` when
PatientDesk's public docs change. While it stays open, later drift is added as
comments.

```sh
gh issue view <N> --comments
```

Read the body **and every comment**. A comment can hold a much larger change
than the body, for example a new model generation. Long reports are easier to
read from a file:

```sh
gh issue view <N> --json comments -q '.comments[0].body' > drift.md
```

Each EN page has a TR twin with the same change. Reading the EN diffs is enough.

## 2. Map the drift to the SDK

Some drift is prose only and needs no change. For the rest, find the SDK side:

| Upstream change | Where it lands |
| --- | --- |
| Request field, model id, voice, style | `src/types.ts`, body built in `src/tts.ts` (`buildBody`) or `src/stt.ts` |
| Response header | `toSpeechResponse` in `src/tts.ts`, field on `SpeechResponse` in `src/types.ts` |
| WebSocket message (TTS) | `socket()` in `src/tts.ts`, `SpeechSocket` in `src/types.ts` |
| WebSocket message (STT) | `transcribeStream()` in `src/stt.ts` |
| New endpoint | a method on the matching API class, exported types in `src/index.ts` |
| Error code or retry rule | `src/client.ts` (`request`), `src/errors.ts` |
| Health or status shape | `src/status.ts`, `AlaniaHealthResponse` in `src/types.ts` |

Check whether the SDK already behaves as the docs now say. Some changes only
need docs.

## 3. Settle the open questions

Before writing code, ask the maintainer what the issue does not decide. The
usual ones:

- **Version:** patch or minor, by the rule in [RELEASE.md](RELEASE.md#2-pick-the-version).
- **Defaults:** whether an SDK default follows a new API default. Changing a
  default is a breaking change.
- **Scope:** which new features go into this release.

Then present the plan with the line `Open questions: none` and wait for a yes.

## 4. Implement

```sh
git switch main && git pull
git switch -c release/X.Y.Z
```

Conventions in `src/`:

- Optional fields are sent only when set:
  `...(params.x !== undefined ? { x: params.x } : {})`.
- Every request type keeps an `extra` field that is merged last, for forward
  compatibility.
- Validate locally only what the docs state as a hard limit (input length,
  dialogue turns). Leave ranges to the server, which answers `bad_request`.
- Socket messages go through the ordered `outgoing` chain in `socket()` (`speak`
  directly, the others through `enqueue`), so they reach the server in call
  order.
- Every public field and method gets a TSDoc comment naming the models it
  applies to.

## 5. Test

Unit tests live in `test/unit/` and use no key and no network:

- `helpers/fetch-mock.mjs`: `mockFetch(handler)` records calls. The handler gets
  `(url, init, n)`, where `n` starts at **1**. `audio()`, `json()` and
  `errorResponse({ status, code, retryAfter })` build responses.
- `helpers/ws-mock.mjs`: `FakeWebSocket` with `open()`, `message()`,
  `binary()`, `serverClose()` and the `sent` array.

Tests import from `dist/`, so `npm test` builds first. Add a test for every new
field, method and error rule. When a default changes, update the tests that
assert the old one, and check `test/live/` and `examples/` for the same
assumption.

## 6. Document

- Update the guides in `docs/md/` that the change touches, and the README. The
  README has an English and a Turkish section.
- Write `docs/md/X.Y.Z.md` ("Upgrading to X.Y.Z"): at a glance, details with an
  example, backward compatibility, verifying. Put breaking changes first.
- Add the guide at the **top** of the Migration section of `NAV` in
  `scripts/build-docs.mjs`. The list runs newest first.
- Run `npm run docs:build` and commit the generated files with the sources.
- The prose check rejects semicolons and em dashes in prose. It exits 0 even
  when it reports issues, so read its output.

## 7. Verify

```sh
npm run typecheck
npm test
npm run docs:build
node scripts/check-docs-prose.mjs
node scripts/check-docs-links.mjs
npm pack --dry-run
```

`npm version X.Y.Z --no-git-tag-version` sets the version in both
`package.json` and `package-lock.json`. Live tests (`npm run full-test`) need an
API key. Run them only when the maintainer asks.

## 8. Commit and open the PR

After approval:

```sh
git add -A
git commit -m "Release X.Y.Z: <what changed>"
git push -u origin release/X.Y.Z
gh pr create --base main --title "Release X.Y.Z: <what changed>" --body-file pr-body.md
```

The PR body has, in this order:

1. `Closes #N.`
2. A **Breaking change** section, if there is one, with the way to keep the old
   behaviour.
3. The changes, one line each.
4. **Verification:** the commands that ran with their results (for example
   `npm test` with the pass count), and what was not tested, such as the live
   API.

## 9. Merge-ready

A PR is ready to merge when:

- CI (`.github/workflows/ci.yml`) is green on Node 20, 22 and 24,
- `gh pr view <N> --json mergeable,mergeStateStatus` shows `MERGEABLE` and
  `CLEAN`,
- the body lists what was and was not verified.

```sh
gh pr checks <N>
```

Report the PR link and its state to the maintainer, then stop. Merge, tag and
publish follow [RELEASE.md](RELEASE.md#5-commit-pr-merge) once the maintainer
approves them.
