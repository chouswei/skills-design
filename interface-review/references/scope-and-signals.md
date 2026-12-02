# Scope and removed signals

Adapted from Jakub Krehel's `interface-review` (MIT), https://github.com/jakubkrehel/skills.

## Default branch and ranges

- Find the default branch from `refs/remotes/origin/HEAD`, then the host CLI; else `git remote set-head origin --auto` (network; writes a ref only; note it). No remote: assume local `main`/`master` and say so.
- Diff a branch against the merge base (three dots). Keep the dots the user wrote for an explicit range.
- `git diff HEAD` misses untracked files. Pair it with `git ls-files --others --exclude-standard`.
- `staged`: `git diff --cached`; read files with `git show :path`.

## Pull requests

- Fetch the head into a tracking ref: `git fetch origin "pull/<n>/head:refs/remotes/pr/<n>"`. Works for forks.
- Diff against the PR's own base (`gh pr view <n> --json baseRefName,baseRefOid`), not the default branch.
- Read files with `git show refs/remotes/pr/<n>:path`. Cite lines against that ref and put its SHA in the scope block.
- Intent = PR title + body; add commit subjects if the body is empty.
- `gh pr status` failing (no CLI, no auth, no host remote) means "no PR found"; offer the other routes.

## Awkward states

- Detached HEAD: merge base against the default branch; name the SHA.
- Shallow clone (empty merge base): `git fetch --deepen=50`, then `--deepen=200`, then report unresolvable.
- Mid-rebase / mid-merge: check `git rev-parse --git-path` for `rebase-merge`, `rebase-apply`, `MERGE_HEAD`, `CHERRY_PICK_HEAD`. If present, stop and say so.
- Unrelated histories or no commits: base unresolvable; stop.
- Renames: review as moves (`--find-renames=40%` if moved and edited); only real edits are in scope.

## Excluded paths

| Category | Patterns |
| --- | --- |
| Lockfiles | `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `bun.lock*`, `Cargo.lock`, `composer.lock`, `Gemfile.lock`, `poetry.lock`, `uv.lock` |
| Snapshots | `__snapshots__/`, `*.snap`, `*.approved.*`, `test-results/`, `playwright-report/` |
| Generated | `dist/`, `build/`, `out/`, `.next/`, `.turbo/`, `.svelte-kit/`, `coverage/`, `storybook-static/`, `*.min.*`, `*.map`, `*.gen.*`, `*.generated.*`, emitted `*.d.ts` |
| Vendored | `vendor/`, `third_party/`, `node_modules/` |
| Binaries | images, fonts, video, PDF |

Keep in scope the code that references an added font or image (type, `alt`, outline). Apply exclusions as pathspecs (`':(glob,exclude)**/dist/**'`) and confirm the count dropped by exactly the files you named. `*.lock` alone misses `package-lock.json` and `pnpm-lock.yaml`.

## Expanding to consumers

Use the project's resolver, else import paths. `git grep <pattern> <ref>` searches that ref; read hits with `git show`. Use `-e` for patterns starting with `-` (CSS custom properties). For tokens, search the token name.

## Removed signals

Search only deleted lines, then read the full hunk:

```bash
git diff -U0 "$BASE" <head> -- . <exclusions> | grep -E '^-' | grep -vE '^--- ' \
  | grep -E 'aria-|role=|alt=|htmlFor|for=|scope=|focus|outline|tabindex|prefers-|lang=|dir=|text-wrap|line-clamp|overflow-wrap|tabular-nums|font-feature|inset-|-inline|-block|<label|<button|<a[ >]|<nav|<main|<ul|motion-'
```

| Removed | Domain | Check |
| --- | --- | --- |
| `aria-label/labelledby/describedby/live`, `role=` | Accessibility | Lost name, description or announcement |
| `alt=`, `<label`, `for=`/`htmlFor`, `scope=` | Accessibility | Lost programmatic association |
| `<button>`, `<a>`, `<nav>`, `<main>`, `<ul>` → `div`/`span` | Accessibility | Keyboard/AT behaviour traded for styling |
| `:focus-visible`, `outline`, `tabindex` | Accessibility | Focus indicator or tab order lost |
| `prefers-reduced-motion` | Accessibility | Motion ignores user setting |
| `prefers-contrast` | Color | Contrast preference ignored |
| Logical props → `left`/`right` | Layout | Direction-aware layout dropped |
| `lang=`, `dir=` | Typography | Language or direction dropped |
| `text-wrap`, `line-clamp`, `overflow-wrap`, `tabular-nums`, `font-feature-settings` | Typography | Wrapping or numerals changed |
| Token → literal, or lighter token | Color | Contrast may now fail; measure |
| User-facing string deleted/shortened | Writing | Label, error or empty state lost information |

Equivalent replacements (not regressions): `aria-label` → `aria-labelledby` to visible text; `role` dropped because the element became native; `outline` → `box-shadow` ring on the same `:focus-visible`; `tabindex="0"` dropped on a now-native control; literal → token of the same value; physical → logical property; string moved to the translation catalogue.
