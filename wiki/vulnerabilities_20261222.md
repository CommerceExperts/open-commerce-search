## #2 – Implicit narrowing conversion in compound assignment

- Severity: **high**
- Tool: CodeQL
- Location: `search-service/src/main/java/de/cxp/ocs/elasticsearch/facets/IntervalFacetCreator.java:144`
- 
  Alert: https://github.com/CommerceExperts/open-commerce-search/security/code-scanning/2

Implicit cast of source type long to narrower destination type int.

---

## #215 – Apache HttpComponents Client async HttpClient does not enforce BUILTIN hostname verification

  | Field | Value |
  |---|---|
  | Severity | **critical** (CVSS 9.1) |
  | Package | `org.apache.httpcomponents.client5:httpclient5` (maven) |
  | Manifest | `indexer-service/pom.xml` |
  | Vulnerable range | `>= 5.4, < 5.6.4` |
  | Fixed in | `5.6.4` |
  | GHSA / CVE | GHSA-72q8-9rgw-5g6j / CVE-2026-71290 |
  | Alert | https://github.com/CommerceExperts/open-commerce-search/security/dependabot/215 |

  ### Description

  Improper TLS hostname verification vulnerability in Apache HttpComponents Client 5.4 or newer. HostnameVerificationPolicy#BUILTIN setting has no effect when used with the async version of HttpClient. An attacker that can intercept and modify traffic between the client and
 the server can impersonate the server by presenting a valid certificate
 for a different domain. 


Please note the classic version of HttpClient is not affected by this vulnerability. 

Affected users are recommended to upgrade to at least version 5.6.4, which fixes the issue.

  ### References

  - https://nvd.nist.gov/vuln/detail/CVE-2026-71290
- https://lists.apache.org/thread/bhf7g2zwpom2ohvwjjjlonc93br2s8vq
- http://www.openwall.com/lists/oss-security/2026/08/13/6
- https://github.com/apache/httpcomponents-client/commit/2422b6c89aaacb8d25823b7535479a6fb5a09d0d
- https://github.com/apache/httpcomponents-client/releases/tag/rel/v5.6.4
- https://github.com/advisories/GHSA-72q8-9rgw-5g6j

---
  
## #213 – cross-spawn: Command injection on Windows when the command is not a plain program name or path

  | Field | Value |
  |---|---|
  | Severity | **high** (CVSS 8.1) |
  | Package | `cross-spawn` (npm) |
  | Manifest | `ocss-frontend/package-lock.json` |
  | Vulnerable range | `>= 7.0.0, < 7.1.1` |
  | Fixed in | `7.1.1` |
  | GHSA / CVE | GHSA-w3gc-668g-rf8f / CVE-2026-137197 |
  | Alert | https://github.com/CommerceExperts/open-commerce-search/security/dependabot/213 |

  ### Description

  ### Impact

On Windows, cross-spawn runs commands that aren't executables, such as batch files (`.bat` and `.cmd`), through `cmd.exe`, and escapes their arguments for it. Batch files need a stricter escaping, because `cmd.exe` parses their arguments a second time. 7.1.0 and 6.0.7 fixed that escaping ([GHSA-ghv9-86vm-4v8m](https://github.com/moxystudio/node-cross-spawn/security/advisories/GHSA-ghv9-86vm-4v8m)), but it only applies when cross-spawn detects that the command is a batch file.

The detection could be bypassed when the command isn't written as a plain program name or path, while `cmd.exe` still runs a batch file:

- the command contains double quotes, e.g. `spawn('"tool.bat"', args)` or `spawn('"tool"', args)`;
- the command contains a space, tab, `,`, `;` or `=`, where `cmd.exe` ends the command name, e.g. `spawn('npm install', args)`, which runs `npm.cmd`;
- the command ends with a tab or other whitespace;
- the `PATHEXT` passed in `options.env` makes `cmd.exe` find a batch file that the parent's `PATHEXT` doesn't.

In those cases the arguments were escaped for a regular program, and an argument such as `"&calc` could run arbitrary commands.

Applications are affected if they run on Windows, pass a command in one of these forms, and pass untrusted input as arguments.

### Patches

Fixed in 7.1.1 and 6.0.8. The command is now always quoted when it runs through `cmd.exe`, so `cmd.exe` treats it as a single name. Double quotes are removed from it first, since Windows file names can't contain them, and it's looked up with the child's `PATHEXT`. As a consequence, the command must be the name or path of a single program, as documented: `spawn('npm install')` now fails with `ENOENT`, like on other platforms.

Versions before 6.0.0 are not maintained and won't be fixed. Upgrade to 7.1.1, or force it with `overrides` in `package.json`.

### Workarounds

Pass the program as the command and its arguments in `args`, without quotes, e.g. `spawn('npm', ['install', ...])`, and don't set `PATHEXT` in `options.env`.

  ### References

  - https://github.com/moxystudio/node-cross-spawn/security/advisories/GHSA-w3gc-668g-rf8f
- https://nvd.nist.gov/vuln/detail/CVE-2026-137197
- https://github.com/moxystudio/node-cross-spawn/pull/196
- https://github.com/moxystudio/node-cross-spawn/pull/197
- https://github.com/moxystudio/node-cross-spawn/commit/4a15965b05415e9f817315206771b25558804b16
- https://github.com/moxystudio/node-cross-spawn/commit/d0ead352a7380492cbb0f6548fa86f19448323c9
- https://github.com/moxystudio/node-cross-spawn/releases/tag/v6.0.8
- https://github.com/moxystudio/node-cross-spawn/releases/tag/v7.1.1
- https://github.com/advisories/GHSA-w3gc-668g-rf8f

---
  
## #212 – minimatch: minimatch.escape() output matches more or less than the literal input

  | Field | Value |
  |---|---|
  | Severity | **medium** (CVSS 5.4) |
  | Package | `minimatch` (npm) |
  | Manifest | `ocss-frontend/package-lock.json` |
  | Vulnerable range | `>= 7.4.0, <= 11.0.7` |
  | Fixed in | `11.0.8` |
  | GHSA / CVE | GHSA-c859-jr93-m5j4 / CVE-2026-140006 |
  | Alert | https://github.com/CommerceExperts/open-commerce-search/security/dependabot/212 |

  ### Description

  ### Summary

`minimatch.escape()` is documented to "Escape all magic characters in a glob pattern, so that it will only ever match literal strings." (README, section `minimatch.escape(pattern, options = {})`). In minimatch 11.0.5 (latest release; `main` is at the `v11.0.5` tag, commit `ea0a4a6`) four classes of input break that contract:

1. A leading `!` is left unescaped. `escape('!secret.txt')` returns `'!secret.txt'`, which is a negated pattern. It matches every path except `secret.txt`, for example `passwd`. This holds in POSIX mode and in `windowsPathsNoEscape` mode.
2. A leading `#` is left unescaped. `escape('#notes.md')` returns `'#notes.md'`, which is a comment pattern. It matches nothing, including `#notes.md`. This holds in both modes.
3. An escaped backslash does not survive brace expansion. For the user text `x\*` (x, backslash, star), `escape()` returns `x\\\*`. Alone, that pattern matches only the literal. When the pattern also contains a brace group, brace-expansion turns `\\` back into a single `\`, so the `*` becomes a live wildcard. The brace group can come from the caller (`escape(u) + '.{js,ts}'`) or, with default options, from the user text itself (`escape('x\\*{,}')`).
4. With `{ windowsPathsNoEscape: true, magicalBraces: true }`, `escape('x{a,b}')` returns `x[{]a,b[}]`. Brace-expansion does not know `[...]` classes and expands it to `x[]a]` and `x[b[]`. The pattern matches `xa` and does not match `x{a,b}`.

The README documents negation and comments for patterns in general (README lines 484-493). The `escape()` section does not mention them, and its contract ("only ever match literal strings") is what callers rely on. The README warns that building a matcher from untrusted user patterns is unsafe. `escape()` is the documented way to make text match only as a literal (README.md:213-214), which is how callers embed untrusted text. These cases are inside that boundary. Behaviors 1 and 3 widen a match (fail open for an allowlist). Behavior 2 empties a match (fail open for a denylist or ignore list). Behavior 4 does both.

### Details

All line numbers refer to tag `v11.0.5`. brace-expansion line numbers refer to brace-expansion 5.0.12, the version installed under `^5.0.12` at test time, file `dist/commonjs/index.js`.

**Behavior 1: leading `!`.**
- `src/escape.ts:22-24`: the comment states that `!` needs no escaping because the parens that make extglobs magic are escaped. That is true for `!(...)`. It ignores pattern-level negation.
- `src/escape.ts:25-32`: none of the four branches escapes `!`. They escape `?*()[]`, plus `\` in POSIX mode and `{}` with `magicalBraces`. A leading `!` passes through.
- `src/index.ts:1360-1374` (`parseNegate`, called from `make()` at `src/index.ts:730`): every leading `!` toggles `this.negate` and is stripped. `match()` then inverts the result.
- `\!` is already a supported way to write a literal `!`. `test/patterns.js:260` has the entry `['!\\!a*', ['a!b', 'd', 'e', '\\!a']]`, which excludes `!ab` and `!abc`. The POSIX part of the fix uses that existing syntax, and `unescape()` already reverses it.
- `test/escape-has-magic.js` checks the `unescape()` round trip and `hasMagic() === false` for every entry in `test/patterns.js`. That list includes `'!a*'` (line 251), `'!\\!a*'` (line 260) and `'# ignore this'` (line 327). The test never checks `negate` or `comment`. A negated literal pattern reports `hasMagic() === false`, so the suite passes. Measured on 11.0.5 with the port described under Suggested fix: 811 of 811 upstream assertions pass, and 6 of 784 added `negate`/`comment` assertions fail (`'!a*'`, `'!\\!a*'` and `'# ignore this'`, each in POSIX and Windows mode).

**Behavior 2: leading `#`.**
- `src/escape.ts:25-32`: no branch handles `#`.
- `src/index.ts:118-120` (`minimatch()` shortcut) and `src/index.ts:719-722` (`make()`): a pattern whose first character is `#` is a comment. `minimatch()` returns `false` and `Minimatch` builds an empty set.

**Behavior 3: escaped backslash collapsed by brace expansion.**
- `src/escape.ts:28` and `src/escape.ts:32`: a literal `\` is escaped as `\\` and a literal `*` as `\*`. The user text `x\*` becomes `x\\\*`.
- `src/index.ts:733` calls `#expandBraces()`, which reaches `braceExpand()` at `src/index.ts:243-257`. When the pattern contains any `{...}` group, `src/index.ts:256` passes the whole pattern to brace-expansion `expand()`.
- brace-expansion `index.js:16` (`slashPattern = /\\\\/g`) and `index.js:54-61` (`escapeBraces`) replace each `\\` pair with a sentinel. `index.js:62-69` (`unescapeBraces`, applied to every result at `index.js:125`) turns that sentinel into one `\` (line 64). `x\\\*.{js,ts}` therefore expands to `x\\*.js` and `x\\*.ts`. In minimatch syntax that is an escaped backslash followed by a live `*`.
- With default options, `escape()` leaves `{` and `}` as they are (see the related note below). The user text can then supply the brace group, and the caller appends nothing: `escape('x\\*{,}')` returns `x\\\*{,}`, which expands to `x\\*` twice and matches `x\anything`. Commit 0d27f1c, which added `magicalBraces` to `escape()`, states that it resolves #234. Neither that commit nor its tests cover braces that turn an escaped `*` into a wildcard. Its tests in `test/escape-has-magic.js` compare `escape()` and `unescape()` strings only, and none of their inputs contains `*`. With `magicalBraces: true` in POSIX mode the user braces are escaped, so a brace group from the caller is required.
- The same collapse drops a literal backslash in front of an escaped brace: `escape('\\{', { magicalBraces: true }) + '.{js,ts}'` gives `\\\{.{js,ts}`, which does not match `\{.js` on 11.0.5.
- The control case without a brace group is correct. The defect is only in the brace-expansion step.
- A large numeric range such as `{1..5000}` (100 or more values, `src/index.ts:263`) is matched without brace-expansion in 11.0.5, so that suffix alone does not trigger behavior 3.

**Behavior 4: `windowsPathsNoEscape` + `magicalBraces`.**
- `src/escape.ts:26-27`: in this mode every magic character, including `{` and `}`, is wrapped in a one-character class: `x{a,b}` becomes `x[{]a,b[}]`. The README and the JSDoc at `src/escape.ts:6-10` justify this by saying a character class "can only be satisfied by that exact character".
- `src/index.ts:599-601`: in this mode backslashes are converted to `/` before parsing, so brace-expansion's `\{` escape is not available to `escape()`.
- `src/index.ts:251-256`: the brace check regex and brace-expansion both see `{]a,b[}` as a brace set. brace-expansion splits it at the comma into `x[]a]` and `x[b[]`. `hasMagic()` returns `true` and the literal does not match itself.

**Related note (not a numbered behavior): default options leave braces live.**
With default options, and with `windowsPathsNoEscape` alone, `escape()` does not escape `{` or `}`. On 11.0.5, `escape('x{a,b}')` returns `x{a,b}`, which matches `xa` and does not match `x{a,b}`. The same holds with `{ windowsPathsNoEscape: true }`. The JSDoc at `src/escape.ts:12-13` says braces are escaped only with `magicalBraces`. The README sentence has no such qualifier. Commit 0d27f1c ("Support `magicalBraces` option in escape/unescape") states that it resolves #234. It made brace escaping opt-in and kept the default. The text of issue #234 itself was not read from this environment. This report treats the gap as a documentation issue, and the fix below does not change it. Either the README should state the `magicalBraces` requirement, or the default should escape braces. The bisection shows the gap in every release from 7.4.0 to 11.0.5.

## Suggested fix

Two parts. Behaviors 1 and 2 are fixed in `src/escape.ts`. Behaviors 3 and 4 cannot be fixed in `escape.ts` alone: every encoding of a literal backslash (`\\`, `[\\]`) and every class encoding of a brace (`[{]`) is rewritten by brace-expansion. The fix for those belongs in `braceExpand()` in `src/index.ts`, which is the single path to brace-expansion (`#expandBraces()` and all its fallbacks call it).

`src/escape.ts`:

```ts
export const escape = (
  s: string,
  {
    windowsPathsNoEscape = false,
    magicalBraces = false,
  }: Pick<MinimatchOptions, 'windowsPathsNoEscape' | 'magicalBraces'> = {},
) => {
  // Inside the pattern, +@! need no escape because the parens that make
  // them magic are escaped. At the start of the pattern, '!' negates and
  // '#' makes a comment, so the first character is handled below.
  const e =
    magicalBraces ?
      windowsPathsNoEscape ?
        s.replace(/[?*()[\]{}]/g, '[$&]')
      : s.replace(/[?*()[\]\\{}]/g, '\\$&')
    : windowsPathsNoEscape ? s.replace(/[?*()[\]]/g, '[$&]')
    : s.replace(/[?*()[\]\\]/g, '\\$&')
  const c = e.charAt(0)
  if (c === '#') {
    return (windowsPathsNoEscape ? '[#]' : '\\#') + e.slice(1)
  }
  if (c === '!') {
    // '[!]' does not work: '[!' opens a negated class. See options (a)
    // and (b) below for windowsPathsNoEscape mode.
    return (windowsPathsNoEscape ? '@(!)' : '\\!') + e.slice(1)
  }
  return e
}
```

`src/unescape.ts`, at the top of `unescape()` (option (a) only):

```ts
  if (windowsPathsNoEscape && s.startsWith('@(!)')) {
    return '!' + unescape(s.slice(4), { windowsPathsNoEscape, magicalBraces })
  }
```

`src/index.ts`, `braceExpand()`, replacing the final `return expand(...)`:

```ts
  // brace-expansion turns each '\\' into '\'. Double every pair, so an
  // escaped backslash comes back as '\\' and cannot make the next escape
  // a live magic character.
  let p = pattern.replace(/\\\\/g, '\\\\\\\\')
  // brace-expansion does not know [...] classes. In windowsPathsNoEscape
  // mode escape() writes a literal brace as '[{]' or '[}]'. Escape the
  // brace inside the class; brace-expansion removes that backslash again.
  if (options.windowsPathsNoEscape || options.allowWindowsEscape === false) {
    p = p.replace(/\[([{}])\]/g, '[\\$1]')
  }
  return expand(p, { max: options.braceExpandMax })
```

Why this is safe:
- brace-expansion 5.0.12 matches `\\` pairs left to right before it looks at `\{`, `\}`, `\,` and `\.` (`index.js:54-61`). The doubling regex also works left to right. Each run of backslashes keeps its parity, so a trailing odd backslash still escapes the next character exactly as before. The only change is that `\\` now comes back as `\\`.
- The `[\{]` and `[\}]` rewrite runs only in `windowsPathsNoEscape` mode. On the `Minimatch` path, `src/index.ts:599-601` has already turned every backslash into `/`, so the inserted backslash is the only one in the string. brace-expansion turns `\{` back into `{` (`index.js:62-69`), so the result contains `[{]` again.
- There is no fallback path. The earlier draft of this fix picked two sentinel characters from U+E000..U+F8FF and fell back to the unprotected `expand()` when the input contained all of them. User text could force that fallback. Measured with that earlier `braceExpand()` change applied to 11.0.5: checks 3, 3b, 4 and 4b pass, and P3 and P4 still fail (3 failed assertions; the PoC prints `8 assertion(s) failed` because that build does not include the `escape.ts` change, so checks 1, 1w, 2 and 2w also fail). This version picks no sentinel, so no input can exhaust one, and every pattern goes through the protected path. A fix that does need sentinels must return `[pattern]` (no expansion) when none is free.
- The doubling depends on brace-expansion's current escape handling. minimatch 11.0.5 requires `^5.0.12`. PoC checks 3 and 3b should become tests so a change in brace-expansion is caught.

Windows mode and a leading `!`: there is no clean encoding. `[!` opens a negated class, and backslash is a path separator in this mode. Measured on 11.0.5 in Windows mode with a trailing `a`: `[!]a`, `[\!]a`, `[[=!=]]a`, `[[.!.]]a` and `./!a` do not match `!a`, and `[!-!]a` matches `ba` and not `!a`. Only `@(!)a` matches `!a` and nothing else among `!a`, `ba`, `a`, `!`, `b`, and it needs extglob. The two options, with measured trade-offs (port of `test/escape-has-magic.js`, 811 upstream assertions):

| Option | `escape('!a', win)` | PoC | Upstream assertions | Trade-off |
|---|---|---|---|---|
| (a) `@(!)` plus the `unescape()` change (shown above) | `@(!)a` | all assertions passed | 804 pass, 7 fail | `hasMagic()` returns `true` for the 7 win32 entries that start with `!` (`'!a*'` twice, `'!!a*'`, `'!\\!a*'`, `'!(.a\|js)@(.*)'`, `'!()y'` twice). Those expectations must change. With `noext: true` the pattern matches neither `!a` nor `b` (fails closed). |
| (a0) `@(!)` without the `unescape()` change | `@(!)a` | all assertions passed | 797 pass, 14 fail | The same 7 `hasMagic()` failures plus 7 failed win32 `unescape()` round trips. |
| (b) leave a leading `!` unescaped in Windows mode | `!a` | 1 assertion failed (1w: `passwd` matches) | 811 pass, 0 fail | Behavior 1 remains in Windows mode. Callers must pass `nonegate: true`; with it, `!a` matches `!a` and not `b`. Document this in the README. |

`[#]` for a leading `#` passes the upstream assertions in all three variants. Option (a) is the version verified below.

Behavior change for patterns that do not come from `escape()`: an escaped backslash next to a brace group now stays a literal backslash. On 11.0.5, `{src,lib}/a\\b.js` (intended: the literal file `a\b.js`) expands to `src/a\b.js` and `lib/a\b.js`, matches `src/ab.js` and does not match `src/a\b.js`. With the fix it matches `src/a\b.js` and not `src/ab.js`. Likewise `a\\{b,c}` matched `ab` and now matches `a\b`. This is a correctness bug fix outside the security scope, but it is visible to users and belongs in the changelog. The public `minimatch.braceExpand()` output changes for the same patterns. No pattern in `test/patterns.js` changes (see the differential below).

Local verification. The three changes were applied to a fresh copy of the installed 11.0.5 `dist/commonjs` and `dist/esm` files, with unpatched 11.0.5 as the control. Variants a0 and b were tested the same way. The TypeScript above was not compiled. The upstream `tap` suite was not run.

- PoC (`poc.js` above): unpatched 11.0.5 prints `14 assertion(s) failed`. Patched: `all assertions passed`. That covers all 11 checks: 1, 1w, 2, 2w, 3, 3b (user-supplied braces), 3c, 4, 4b, P3 and P4 (the private-use-character fallback bypass).
- Port of `test/escape-has-magic.js` (the `tap` snapshot is replaced by a comparison of `[set, hasMagic()]` with unpatched 11.0.5):

  | Build | Upstream assertions | Snapshot substitute | Added `negate`/`comment` assertions |
  |---|---|---|---|
  | 11.0.5 | 811 pass, 0 fail | 196 of 196 equal | 778 pass, 6 fail |
  | option (a) | 804 pass, 7 fail | 196 of 196 equal | 784 pass, 0 fail |
  | option (a0) | 797 pass, 14 fail | 196 of 196 equal | 784 pass, 0 fail |
  | option (b) | 811 pass, 0 fail | 196 of 196 equal | 782 pass, 2 fail |

  All 7 failures for option (a) are the win32 `hasMagic() === false` assertions listed in the table above.
- Differential over `test/patterns.js` (unpatched 11.0.5 against option (a)): 196 string patterns, matched against the 135 distinct file names in the expected-result lists of that file. `braceExpand()` output: 196 comparisons, 0 differences. Match results: 26,460 comparisons, 0 differences. The script also escapes every pattern in four modes (POSIX, POSIX + `magicalBraces`, Windows, Windows + `magicalBraces`) and checks that the escaped pattern matches its own literal. In Windows mode the literal is compared with backslashes converted to `/`, because backslash is a path separator in that mode. Unpatched: 15, 6, 15 and 15 misses. Patched: 12, 3, 12 and 3. The patch fixes 21 misses and introduces none. The 30 that remain are the related default-brace note (9 brace entries, 8 distinct patterns because `*(a|{b|c,c})` appears twice in `test/patterns.js`, in POSIX and Windows mode without `magicalBraces`: 18 misses) and 3 patterns with `..` segments in all four modes (12 misses), which is path normalization.
- Random inputs: 20,000 inputs of 1 to 6 characters over `!#\*?{},[]()ab.+@-`, with `magicalBraces: true`, POSIX and Windows mode, with and without an appended `.{js,ts}`. Each escaped pattern is checked against its literal and against the probe paths `a`, `ab`, `passwd`, `a.js`, `b.js`, `x` and the empty string. In Windows mode the literal is compared with backslashes converted to `/`, because backslash is a path separator in that mode. In the `.{js,ts}` mode, `.js` is appended to the literal and to each probe path that does not already end in `.js`. A self-miss is a pattern that does not match its literal. An over-match is a pattern that matches at least one probe path.

  | Mode | 11.0.5 self-misses / over-matches | option (a) self-misses / over-matches |
  |---|---|---|
  | POSIX | 163 / 2099 | 0 / 0 |
  | POSIX + `.{js,ts}` | 4516 / 2886 | 0 / 0 |
  | Windows | 171 / 2107 | 16 / 16 |
  | Windows + `.{js,ts}` | 163 / 2099 | 0 / 0 |

  The 16 remaining Windows cases are two distinct strings, `@@\..` and `![\..`, each generated 8 times. Each case is both a self-miss and an over-match. Both strings end in a backslash followed by `..`, which becomes a `..` path segment. That is path normalization, not escaping.

Tests to add:
- `escape('!x')`, `escape('#x')`, `escape('x\\*') + '.{a,b}'`, and `escape('x{a,b}', { windowsPathsNoEscape: true, magicalBraces: true })` must each match the literal and must not match `x`, `a`, or `passwd`.
- `escape('x\\*{,}')` with default options must not match `x\anything`.
- `escape('!a', { windowsPathsNoEscape: true })` must match `!a` and not `b`. The `noext: true` behavior must be decided and asserted.
- Escaped text that contains every character from U+E000 to U+F8FF, plus `.{js,ts}`, must not match a wildcard path.
- `test/escape-has-magic.js` should assert `negate === false` and `comment === false`. With option (a), its win32 `hasMagic()` expectations for inputs that start with `!` change to `true`.

## Affected versions by behavior

GHSA form field: `>= 7.4.0, <= 11.0.5`. `escape()` first shipped in 7.4.0 (commit `327cb60`). 7.3.0 has no `escape` export. Per behavior:

- Behavior 1 (leading `!`) and behavior 2 (leading `#`): `>= 7.4.0, <= 11.0.5`, no gaps. The brace-expansion version has no effect.
- Behavior 3 (escaped backslash plus brace group, including 3b): depends on the brace-expansion version that is installed. Vulnerable with brace-expansion 2.x (all 12 releases, 2.0.0 to 2.1.7) and with 5.0.4 to 5.0.12. Not vulnerable with 4.0.0, 4.0.1, 5.0.2, 5.0.3 and `@isaacs/brace-expansion` 5.0.0 and 5.0.1. Those turn `x\\\*.{js,ts}` into `x\..js` and `x\..ts`, so even the literal stops matching (fails closed). On a fresh install that gives `>= 7.4.0 < 10.0.0 || 10.0.1 || >= 10.1.3 <= 11.0.5`. 9.0.6 to 9.0.8, 10.1.3 and 10.2.0 to 10.2.4 declare `^5.0.2` and are not affected when a lockfile pins brace-expansion 5.0.2 or 5.0.3. 10.0.0 and 10.0.2 (`^4.x`) and 10.0.3 to 10.1.2 (`@isaacs/brace-expansion ^5.0.x`) are not affected.
- Behavior 4 (`windowsPathsNoEscape` + `magicalBraces`): `>= 10.1.0, <= 11.0.5`, no gaps. `escape()` gained the `magicalBraces` option in 10.1.0 (commit `0d27f1c`). Before that it returns `x{a,b}` unchanged, which is the related default-brace note, not behavior 4.

Bisection: all 50 releases from 7.3.0 to 11.0.5 were installed, each in its own directory with `npm i --ignore-scripts minimatch@V`, and tested in one process per install. Results on a fresh install (B3 and B3b gave the same result in every release):

| minimatch | brace-expansion declared -> installed | B1 | B2 | B3 / B3b | B4 |
|---|---|---|---|---|---|
| 7.3.0 | ^2.0.1 -> 2.1.7 | no `escape()` | - | - | - |
| 7.4.0 - 9.0.5 | ^2.0.1 or ^2.0.2 -> 2.1.7 | yes | yes | yes | option absent |
| 9.0.6 - 9.0.8 | ^5.0.2 -> 5.0.12 | yes | yes | yes | option absent |
| 9.0.9 | ^2.0.2 -> 2.1.7 | yes | yes | yes | option absent |
| 10.0.0 | ^4.0.0 -> 4.0.1 | yes | yes | no (fails closed) | option absent |
| 10.0.1 | ^2.0.1 -> 2.1.7 | yes | yes | yes | option absent |
| 10.0.2 | ^4.0.1 -> 4.0.1 | yes | yes | no (fails closed) | option absent |
| 10.0.3 | @isaacs ^5.0.0 -> 5.0.1 | yes | yes | no (fails closed) | option absent |
| 10.1.0 - 10.1.2 | @isaacs ^5.0.0 or ^5.0.1 -> 5.0.1 | yes | yes | no (fails closed) | yes |
| 10.1.3 - 10.2.4 | ^5.0.2 -> 5.0.12 | yes | yes | yes | yes |
| 10.2.5 - 10.2.6 | ^5.0.5 or ^5.0.8 -> 5.0.12 | yes | yes | yes | yes |
| 11.0.0 - 11.0.5 | ^5.0.12 -> 5.0.12 | yes | yes | yes | yes |

The brace-expansion boundary was confirmed with npm `overrides`: minimatch 10.2.0 with brace-expansion 5.0.3 is not affected and with 5.0.4 is affected; 9.0.6 with 5.0.2 is not affected; 7.4.0 with 2.0.1 is affected. Each of the 27 brace-expansion releases that minimatch 7.4.0 to 11.0.5 can resolve (2.0.0 to 2.1.7, 4.0.0, 4.0.1, 5.0.2 to 5.0.12, and `@isaacs/brace-expansion` 5.0.0 and 5.0.1) was also fed `x\\\*.{js,ts}` directly, with the results listed above. No minimatch release declares brace-expansion 3.x, so 3.0.0 to 3.0.9 were not tested.

## Credits

Reported by: agntflw

### Proof of concept

Setup: `npm i minimatch@11.0.5`, save the script as `poc.js` in the same directory, then run `node poc.js`. The script has no other dependencies.

```js
// PoC: minimatch.escape() output that does not match only the literal input.
// Setup: npm i minimatch@11.0.5   Run: node poc.js
'use strict'
const { minimatch, escape, braceExpand } = require('minimatch')
const version = require('minimatch/package.json').version
const braceVersion = require('brace-expansion/package.json').version
console.log('minimatch ' + version + ', brace-expansion ' + braceVersion)

// Long inputs are printed as a short form.
const PUA = Array.from({ length: 0xf8ff - 0xe000 + 1 }, (_, i) =>
  String.fromCharCode(0xe000 + i)).join('')
const show = s => JSON.stringify(s.split(PUA).join('<U+E000..U+F8FF>'))

let failures = 0
function check(n, title, user, pattern, opts, cases) {
  console.log('\n[' + n + '] ' + title)
  console.log('    user input : ' + show(user))
  console.log('    options    : ' + JSON.stringify(opts))
  console.log('    pattern    : ' + show(pattern))
  for (const [path, expected] of cases) {
    const actual = minimatch(path, pattern, opts)
    const ok = actual === expected
    if (!ok) failures++
    console.log('    ' + (ok ? 'ok  ' : 'FAIL') + ' match(' + show(path) +
      ') expected=' + expected + ' actual=' + actual)
  }
}

// 1. Leading '!' is not escaped; the pattern is negated.
{
  const user = '!secret.txt'
  check(1, "leading '!' becomes negation", user, escape(user), {}, [
    ['!secret.txt', true],
    ['passwd', false],
    ['.env.production', false],
  ])
  const w = { windowsPathsNoEscape: true }
  check('1w', "leading '!' becomes negation (windowsPathsNoEscape)", user,
    escape(user, w), w, [
      ['!secret.txt', true],
      ['passwd', false],
    ])
}

// 2. Leading '#' is not escaped; the pattern is a comment.
{
  const user = '#notes.md'
  check(2, "leading '#' becomes a comment", user, escape(user), {}, [
    ['#notes.md', true],
  ])
  const w = { windowsPathsNoEscape: true }
  check('2w', "leading '#' becomes a comment (windowsPathsNoEscape)", user,
    escape(user, w), w, [
      ['#notes.md', true],
    ])
}

// 3. Escaped backslash is collapsed by brace expansion; '*' becomes live.
{
  const user = 'x\\*' // three characters: x, backslash, star
  const pattern = escape(user) + '.{js,ts}'
  check(3, 'escaped backslash collapsed by a caller-added brace group', user,
    pattern, {}, [
      ['x\\*.js', true],
      ['x\\anything.js', false],
    ])
  console.log('    braceExpand: ' + JSON.stringify(braceExpand(pattern)))

  // 3b. Default options leave braces unescaped, so the user text itself
  // can supply the brace group. The caller appends nothing.
  const user3b = 'x\\*{,}'
  const p3b = escape(user3b)
  check('3b', 'escaped backslash collapsed by a user-supplied brace group',
    user3b, p3b, {}, [
      ['x\\anything', false],
    ])
  console.log('    braceExpand: ' + JSON.stringify(braceExpand(p3b)))

  const control = escape(user) + '.js'
  check('3c', 'control: same input, no brace group', user, control, {}, [
    ['x\\*.js', true],
    ['x\\anything.js', false],
  ])
}

// 4. windowsPathsNoEscape + magicalBraces: '[{]' and '[}]' are split by
// brace expansion.
{
  const opts = { windowsPathsNoEscape: true, magicalBraces: true }
  const user = 'x{a,b}'
  const pattern = escape(user, opts)
  check(4, 'windowsPathsNoEscape + magicalBraces: class-wrapped braces expanded',
    user, pattern, opts, [
      ['x{a,b}', true],
      ['xa', false],
    ])
  console.log('    braceExpand: ' + JSON.stringify(braceExpand(pattern, opts)))
  const p4b = pattern + '.{js,ts}'
  check('4b', 'same, with a caller-added brace group', user, p4b, opts, [
    ['x{a,b}.js', true],
    ['xa.js', false],
  ])
}

// P. Private-use characters in the user text. A fix that picks sentinel
// characters from U+E000..U+F8FF must not fall back to the unprotected
// expansion when the input contains all of them.
{
  const user = 'x\\*' + PUA
  const pattern = escape(user) + '.{js,ts}'
  check('P3', 'behavior 3 with every U+E000..U+F8FF character in the input',
    user, pattern, {}, [
      ['x\\*' + PUA + '.js', true],
      ['x\\ZZZ' + PUA + '.js', false],
    ])
  const opts = { windowsPathsNoEscape: true, magicalBraces: true }
  const user4 = '{q,b}' + PUA
  check('P4', 'behavior 4 with every U+E000..U+F8FF character in the input',
    user4, escape(user4, opts), opts, [
      ['{q,b}' + PUA, true],
      ['b' + PUA, false],
    ])
}

console.log('\n' + (failures ? failures + ' assertion(s) failed: escape() output did not match only the literal input.' : 'all assertions passed'))
```

Output on macOS, Node.js v24.2.0, minimatch 11.0.5, brace-expansion 5.0.12:

```text
$ node poc.js
minimatch 11.0.5, brace-expansion 5.0.12

[1] leading '!' becomes negation
    user input : "!secret.txt"
    options    : {}
    pattern    : "!secret.txt"
    ok   match("!secret.txt") expected=true actual=true
    FAIL match("passwd") expected=false actual=true
    FAIL match(".env.production") expected=false actual=true

[1w] leading '!' becomes negation (windowsPathsNoEscape)
    user input : "!secret.txt"
    options    : {"windowsPathsNoEscape":true}
    pattern    : "!secret.txt"
    ok   match("!secret.txt") expected=true actual=true
    FAIL match("passwd") expected=false actual=true

[2] leading '#' becomes a comment
    user input : "#notes.md"
    options    : {}
    pattern    : "#notes.md"
    FAIL match("#notes.md") expected=true actual=false

[2w] leading '#' becomes a comment (windowsPathsNoEscape)
    user input : "#notes.md"
    options    : {"windowsPathsNoEscape":true}
    pattern    : "#notes.md"
    FAIL match("#notes.md") expected=true actual=false

[3] escaped backslash collapsed by a caller-added brace group
    user input : "x\\*"
    options    : {}
    pattern    : "x\\\\\\*.{js,ts}"
    ok   match("x\\*.js") expected=true actual=true
    FAIL match("x\\anything.js") expected=false actual=true
    braceExpand: ["x\\\\*.js","x\\\\*.ts"]

[3b] escaped backslash collapsed by a user-supplied brace group
    user input : "x\\*{,}"
    options    : {}
    pattern    : "x\\\\\\*{,}"
    FAIL match("x\\anything") expected=false actual=true
    braceExpand: ["x\\\\*","x\\\\*"]

[3c] control: same input, no brace group
    user input : "x\\*"
    options    : {}
    pattern    : "x\\\\\\*.js"
    ok   match("x\\*.js") expected=true actual=true
    ok   match("x\\anything.js") expected=false actual=false

[4] windowsPathsNoEscape + magicalBraces: class-wrapped braces expanded
    user input : "x{a,b}"
    options    : {"windowsPathsNoEscape":true,"magicalBraces":true}
    pattern    : "x[{]a,b[}]"
    FAIL match("x{a,b}") expected=true actual=false
    FAIL match("xa") expected=false actual=true
    braceExpand: ["x[]a]","x[b[]"]

[4b] same, with a caller-added brace group
    user input : "x{a,b}"
    options    : {"windowsPathsNoEscape":true,"magicalBraces":true}
    pattern    : "x[{]a,b[}].{js,ts}"
    FAIL match("x{a,b}.js") expected=true actual=false
    FAIL match("xa.js") expected=false actual=true

[P3] behavior 3 with every U+E000..U+F8FF character in the input
    user input : "x\\*<U+E000..U+F8FF>"
    options    : {}
    pattern    : "x\\\\\\*<U+E000..U+F8FF>.{js,ts}"
    ok   match("x\\*<U+E000..U+F8FF>.js") expected=true actual=true
    FAIL match("x\\ZZZ<U+E000..U+F8FF>.js") expected=false actual=true

[P4] behavior 4 with every U+E000..U+F8FF character in the input
    user input : "{q,b}<U+E000..U+F8FF>"
    options    : {"windowsPathsNoEscape":true,"magicalBraces":true}
    pattern    : "[{]q,b[}]<U+E000..U+F8FF>"
    FAIL match("{q,b}<U+E000..U+F8FF>") expected=true actual=false
    FAIL match("b<U+E000..U+F8FF>") expected=false actual=true

14 assertion(s) failed: escape() output did not match only the literal input.
```

Notes on the output:
- In checks 1 and 1w, `!secret.txt` matches itself only because the negated pattern excludes `secret.txt`, not `!secret.txt`. `passwd` shows the negation.
- The script has 11 numbered checks (1, 1w, 2, 2w, 3, 3b, 3c, 4, 4b, P3, P4). Each check makes one or more match assertions. The final line counts failed assertions, not checks: on 11.0.5, 14 assertions fail across 10 checks.
- Check 3c is the control. The same escaped text without a brace group behaves correctly.
- Checks P3 and P4 put every character from U+E000 to U+F8FF (6400 characters) into the user text. They exist to test fixes that pick sentinel characters from that range. On 11.0.5 they fail the same way as checks 3 and 4.

### Impact

The impact depends on how the application uses the result. The precondition for every case is an application that passes user-controlled text through `escape()` and uses the resulting pattern for an access, filter, or exclusion decision. Each case below follows that pattern.

1. **Leading `!`, allowlist.** A file-sharing feature builds an allow pattern per shared file: `allow.push(escape(fileName))`, then grants access when `minimatch(requestedPath, p)` is true for any `p`. A tenant uploads a file named `!a.txt` and shares it. The share grants access to every path except `a.txt`, including other files in the same scope. If the list is a denylist instead, the same file name blocks every other path.
2. **Leading `#`, denylist or ignore list.** A backup or publish step excludes user-selected files: `exclude.push(escape(name))`. A file named `#secret#` (the Emacs autosave naming scheme) or `#notes.md` is never excluded and is uploaded or published. No error is reported.
3. **Backslash plus brace group, allowlist.** An application allows a user-selected base name with known extensions: `escape(name) + '.{js,ts}'`. On POSIX, `\` is a legal file name character. A user who can create a file named `x\*` gets a pattern that matches any file in that directory whose name starts with `x\` and ends in `.js` or `.ts`. With default options the application does not need to add a brace group: the name `x\*{,}` alone gives a pattern that matches any name that starts with `x\`. The over-match is limited to one path segment, to the user's chosen prefix, and to names that contain a literal backslash.
4. **`windowsPathsNoEscape` + `magicalBraces`.** An application on Windows escapes names with both options so braces are literal. The name `report{draft,final}.docx` becomes `report[{]draft,final[}].docx`, which expands to `report[]draft].docx` and `report[final[].docx`. That pattern matches any name made of `report`, one character from `]draft` or `final[`, and `.docx` (for example `reportd.docx`, `reporta.docx`, `report].docx`, `report[.docx`). It does not match `report{draft,final}.docx`. For the input `{secret,b}` the pattern matches any one-character name from `]secret` or `b[` (for example `b`, `[`, `]`, `s`), and does not match `{secret,b}` or `secret`. A denylist entry silently fails to block the file. An allowlist entry admits unrelated names.

This is not remote code execution and not a denial of service. It is an integrity and confidentiality issue in security decisions that rely on `escape()`.

Workarounds until a fix ships (each measured on 11.0.5):
- Behaviors 1 and 2: pass `{ nonegate: true, nocomment: true }` when matching escaped patterns. With `nonegate`, `escape('!secret.txt')` matches `!secret.txt` and not `passwd`. With `nocomment`, `escape('#notes.md')` matches `#notes.md`. This covers both modes.
- Behavior 3: do not combine escaped text with a brace group, and use `{ magicalBraces: true }` so user braces are escaped. Passing `nobrace: true` stops the over-match (`x\anything.js` no longer matches), but the caller's brace group then becomes literal: `x\*.js` no longer matches either, and only `x\*.{js,ts}` does. Expand the group in application code instead.
- Behavior 4: pass `nobrace: true` when matching. With `{ windowsPathsNoEscape: true, magicalBraces: true, nobrace: true }`, `x[{]a,b[}]` matches `x{a,b}` and not `xa`. On POSIX, `{ magicalBraces: true }` without `windowsPathsNoEscape` gives `x\{a,b\}`, which matches only the literal. Dropping `magicalBraces` does not help: `escape('x{a,b}', { windowsPathsNoEscape: true })` returns `x{a,b}`, which matches `xa` and not the literal.

  ### References

  - https://github.com/isaacs/minimatch/security/advisories/GHSA-c859-jr93-m5j4
- https://nvd.nist.gov/vuln/detail/CVE-2026-140006
- https://github.com/isaacs/minimatch/commit/784603e09641970d2ba2caf8c73a95d1015cc67d
- https://github.com/advisories/GHSA-c859-jr93-m5j4

---
  
## #211 – cross-spawn: Argument injection on Windows via backslashes before a double quote

  | Field | Value |
  |---|---|
  | Severity | **high** (CVSS 0) |
  | Package | `cross-spawn` (npm) |
  | Manifest | `ocss-frontend/package-lock.json` |
  | Vulnerable range | `>= 7.0.4, < 7.1.0` |
  | Fixed in | `7.1.0` |
  | GHSA / CVE | GHSA-m6qr-m48x-3xhh / CVE-2026-137198 |
  | Alert | https://github.com/CommerceExperts/open-commerce-search/security/dependabot/211 |

  ### Description

  ### Impact

On Windows, when `cross-spawn` runs a command through `cmd.exe`, it quotes each argument and doubles the backslashes that precede a double quote or the end of the argument, so that they aren't taken as escaping the quote.

Since `7.0.4`, `7.0.5` and `6.0.6`, which changed the regular expressions to fix a ReDoS vulnerability (GHSA-3xgq-45jj-v275), backslash runs weren't doubled correctly: `7.0.4` didn't double them at all, and `7.0.5`, `7.0.6` and `6.0.6` added only one backslash to each run. An argument with two or more backslashes before a double quote, or at its end, had its closing quote escaped, which let it split into extra arguments or swallow the next ones:

```js
const spawn = require('cross-spawn');

// On Windows, the program received two arguments: `x\\` and `--evil`
spawn.sync('foo.cmd', ['x\\\\" --evil']);
```

The caller can't tell: the command still exits successfully and nothing is written to stderr. Even an ordinary directory path such as `C:\some\dir\\` makes the caller's following arguments disappear.

Applications are affected if they pass untrusted input as arguments to a command that runs through `cmd.exe` on Windows, which includes every npm cmd-shim in `node_modules/.bin`. The impact depends on the program: one that accepts extra arguments may act on the injected ones, e.g. a tool called with `--check` receiving an injected `--write`, while one that rejects an unexpected argument fails instead. This doesn't allow running other commands. Other platforms aren't affected.

### Patches

This is fixed in `7.1.0` and `6.0.7`, which escape backslashes with a loop that handles any number of them in linear time.

### Workarounds

Validate untrusted input so that only a safe subset is allowed.

### Credits

MOXY Studio thanks Duong Bui Thai ([LinkedIn](https://www.linkedin.com/in/thaiducng/)) for privately reporting this vulnerability, and both @trackoor and @ogffx for independently reporting and fixing it in #188 and #190.

  ### References

  - https://github.com/moxystudio/node-cross-spawn/security/advisories/GHSA-m6qr-m48x-3xhh
- https://nvd.nist.gov/vuln/detail/CVE-2026-137198
- https://github.com/moxystudio/node-cross-spawn/issues/188
- https://github.com/moxystudio/node-cross-spawn/pull/160
- https://github.com/moxystudio/node-cross-spawn/pull/162
- https://github.com/moxystudio/node-cross-spawn/pull/191
- https://github.com/moxystudio/node-cross-spawn/pull/192
- https://github.com/moxystudio/node-cross-spawn/commit/1b71aa519a2e4f97d1f3ee27f0e2fc24ba17cf1a
- https://github.com/moxystudio/node-cross-spawn/commit/244ffeaa8473de0080c93ebbf779bb953b94114b
- https://github.com/moxystudio/node-cross-spawn/releases/tag/v6.0.7
- https://github.com/moxystudio/node-cross-spawn/releases/tag/v7.1.0
- https://github.com/advisories/GHSA-m6qr-m48x-3xhh

---
  
## #210 – Next.js: Cross-user cache disclosure and poisoning in Next.js use cache with binary arguments

  | Field | Value |
  |---|---|
  | Severity | **medium** (CVSS 0) |
  | Package | `next` (npm) |
  | Manifest | `ocss-frontend/package-lock.json` |
  | Vulnerable range | `>= 16.0.0, <= 16.4.4` |
  | Fixed in | `16.4.5` |
  | GHSA / CVE | GHSA-rhh4-g77r-r9qj / CVE-2026-119349 |
  | Alert | https://github.com/CommerceExperts/open-commerce-search/security/dependabot/210 |

  ### Description

  Next.js App Router applications that pass binary arguments (such as Uint8Array or Blob values) to functions using the `use cache` directive can produce identical cache keys for distinct arguments, allowing cached results to be shared across users — cross-user disclosure of cached data or cache poisoning. This affects applications using `use cache` with binary arguments.

  ### References

  - https://github.com/vercel/next.js/security/advisories/GHSA-rhh4-g77r-r9qj
- https://nvd.nist.gov/vuln/detail/CVE-2026-119349
- https://github.com/vercel/next.js/commit/6596840a0fa3c2633735b05e41ca3d9ab01ece41
- https://github.com/vercel/next.js/releases/tag/v16.4.5
- https://nextjs.org/blog/november-2026-security-release
- https://github.com/advisories/GHSA-rhh4-g77r-r9qj

---
  
## #209 – Next.js: Cross-client response injection and disclosure in self-hosted Next.js applications forwarding fetched responses

  | Field | Value |
  |---|---|
  | Severity | **medium** (CVSS 0) |
  | Package | `next` (npm) |
  | Manifest | `ocss-frontend/package-lock.json` |
  | Vulnerable range | `>= 16.0.0, <= 16.4.4` |
  | Fixed in | `16.4.5` |
  | GHSA / CVE | GHSA-pc58-hwjq-p385 / CVE-2026-119348 |
  | Alert | https://github.com/CommerceExperts/open-commerce-search/security/dependabot/209 |

  ### Description

  Self-hosted Next.js applications (App Router route handlers and the fetch cache) that return a fetched upstream response unchanged can emit a response whose declared framing does not match the body actually sent. When such an application sits behind an HTTP/1.1 reverse proxy that permits pipelined response queueing, a crafted upstream response can desynchronize responses between clients, enabling response injection and disclosure of other clients' responses.

  ### References

  - https://github.com/vercel/next.js/security/advisories/GHSA-pc58-hwjq-p385
- https://nvd.nist.gov/vuln/detail/CVE-2026-119348
- https://github.com/vercel/next.js/commit/2842833be3a5a1e5fef0c5fb8c96df74742eef2a
- https://github.com/vercel/next.js/commit/848ec29a3fbe68c02edb022efe19b04356997c32
- https://github.com/vercel/next.js/releases/tag/v15.5.29
- https://github.com/vercel/next.js/releases/tag/v16.4.5
- https://nextjs.org/blog/november-2026-security-release
- https://github.com/advisories/GHSA-pc58-hwjq-p385

---
  
## #208 – Next.js: SVG rejection bypass in the image optimization

  | Field | Value |
  |---|---|
  | Severity | **medium** (CVSS 0) |
  | Package | `next` (npm) |
  | Manifest | `ocss-frontend/package-lock.json` |
  | Vulnerable range | `>= 16.0.0, <= 16.4.4` |
  | Fixed in | `16.4.5` |
  | GHSA / CVE | GHSA-7qx7-33qx-rqx2 / CVE-2026-119347 |
  | Alert | https://github.com/CommerceExperts/open-commerce-search/security/dependabot/208 |

  ### Description

  On self-hosted deployments, the Next.js image optimizer (`/_next/image`) can be made to process an attacker-supplied SVG even when SVG support is disabled with `dangerouslyAllowSVG: false` (the default). This reaches an SVG parser the application intended to keep disabled, increasing exposure to denial of service and SVG decoder vulnerabilities.

  ### References

  - https://github.com/vercel/next.js/security/advisories/GHSA-7qx7-33qx-rqx2
- https://nvd.nist.gov/vuln/detail/CVE-2026-119347
- https://github.com/vercel/next.js/commit/4f133352e639589ad9872b9b55307b89b258e41b
- https://github.com/vercel/next.js/commit/e66e656e7d423a828bdca5f87e82cef7038c57a6
- https://github.com/vercel/next.js/releases/tag/v15.5.29
- https://github.com/vercel/next.js/releases/tag/v16.4.5
- https://nextjs.org/blog/november-2026-security-release
- https://github.com/advisories/GHSA-7qx7-33qx-rqx2

---
  
## #207 – Next.js: HttpOnly cookie exposure through internal response header on Next.js Edge runtime routes

  | Field | Value |
  |---|---|
  | Severity | **medium** (CVSS 0) |
  | Package | `next` (npm) |
  | Manifest | `ocss-frontend/package-lock.json` |
  | Vulnerable range | `>= 16.0.0, <= 16.4.4` |
  | Fixed in | `16.4.5` |
  | GHSA / CVE | GHSA-f3mh-rxg3-f5g2 / CVE-2026-119346 |
  | Alert | https://github.com/CommerceExperts/open-commerce-search/security/dependabot/207 |

  ### Description

  Next.js applications that set cookies through `NextResponse` on Edge runtime routes — App Router route handlers and Pages Router Edge API routes — send an internal `x-middleware-set-cookie` header in the public response, duplicating the cookie value and its attributes. This makes HttpOnly cookies, such as session tokens, readable by JavaScript running on the same origin when an application sets a sensitive cookie on an affected response.

  ### References

  - https://github.com/vercel/next.js/security/advisories/GHSA-f3mh-rxg3-f5g2
- https://nvd.nist.gov/vuln/detail/CVE-2026-119346
- https://github.com/vercel/next.js/commit/809be725f033ec7aa4c658ba2b7a084cb039d1f2
- https://github.com/vercel/next.js/commit/9fc04bd869ded4900bed7d069832aa2c5f56fa29
- https://github.com/vercel/next.js/releases/tag/v15.5.29
- https://github.com/vercel/next.js/releases/tag/v16.4.5
- https://nextjs.org/blog/november-2026-security-release
- https://github.com/advisories/GHSA-f3mh-rxg3-f5g2

---
  
## #206 – Next.js: Cache poisoning of shared fallback shells in Cache Components via request-supplied placeholder route params

  | Field | Value |
  |---|---|
  | Severity | **medium** (CVSS 0) |
  | Package | `next` (npm) |
  | Manifest | `ocss-frontend/package-lock.json` |
  | Vulnerable range | `>= 16.4.0, <= 16.4.4` |
  | Fixed in | `16.4.5` |
  | GHSA / CVE | GHSA-vvgp-ww4w-46vf / CVE-2026-119350 |
  | Alert | https://github.com/CommerceExperts/open-commerce-search/security/dependabot/206 |

  ### Description

  Self-hosted Next.js applications served with `next start` and built with `cacheComponents: true` but without Partial Prefetching accept a request-supplied route param value as a prerender placeholder. One unauthenticated GET request can poison the fallback shell cache entry that a family of routes shares.

Such a route is served from a shell that keeps its never-prerenderable params as placeholders, so every value of those params shares one cache entry. A path segment equal to the percent-encoded, bracketed name of its own route param is treated as an unresolved placeholder, and only that param is deferred. A layout above it then renders its concrete value into the shell during the blocking render, and the result, including its HTTP status, is stored under the shared key.

Depending on the application, the stored entry is one of the following:

- A persistent 404, when the layout rejects the value with `notFound()`: served to every URL under the shell key with `"revalidate": false`, across server restarts, with no error logged.
- A substituted param value, when the layout renders the value: the server-rendered HTML renders the attacker's value for that param in place of the visitor's own. A JavaScript client corrects it on hydration. No markup or script injection is possible, and no data is disclosed.

### Preconditions

1. `cacheComponents: true` with `partialPrefetching` unset or `false`.
2. Self-hosted serving with `next start`.
3. A dynamic route with a prerenderable param (`generateStaticParams`) whose requested value was not generated at build time.
4. At least two never-prerenderable params below it: a layout reading the shallower one inside a Suspense boundary, and a deeper one the request supplies as the placeholder.
5. A blocking fallback shell.

### Workarounds

Set `partialPrefetching: true` in `next.config`. Otherwise, apps should upgrade to the patched version as soon as possible.

  ### References

  - https://github.com/vercel/next.js/security/advisories/GHSA-vvgp-ww4w-46vf
- https://nvd.nist.gov/vuln/detail/CVE-2026-119350
- https://github.com/vercel/next.js/commit/18eeffb5fabd91911852d44cf56948b3f2cbee04
- https://github.com/vercel/next.js/releases/tag/v16.4.5
- https://nextjs.org/blog/november-2026-security-release
- https://github.com/advisories/GHSA-vvgp-ww4w-46vf

---
  
## #205 – Next.js: Cache leak across root param values in nested 'use cache' functions via delayed inner stream metadata

  | Field | Value |
  |---|---|
  | Severity | **medium** (CVSS 0) |
  | Package | `next` (npm) |
  | Manifest | `ocss-frontend/package-lock.json` |
  | Vulnerable range | `>= 16.2.0, <= 16.4.4` |
  | Fixed in | `16.4.5` |
  | GHSA / CVE | GHSA-vc7v-qv4w-wrv8 / CVE-2026-119351 |
  | Alert | https://github.com/CommerceExperts/open-commerce-search/security/dependabot/205 |

  ### Description

  With Cache Components enabled, an outer `'use cache'` function can be keyed incorrectly even when its inner `'use cache'` call generates a fresh entry. If the inner function reads a root param (via `next/root-params`) and returns a value that still contains pending promises — for example an object with data that is ready immediately alongside slower data — React Flight delivers the ready portion to the outer function before the inner entry has finished publishing its root param dependencies. The outer function can then finish, and its cache entry is persisted under a key that omits that root param. The entry is written once and reused for all root param values, so a response for one root param value can serve content produced for a different value. Entries written this way can also ignore tag invalidation and cache lifetimes of the nested caches they consumed.

What values are leaked cannot be attacker controlled. Which value's content is served depends only on which invocation wrote the entry first.

This is a variant of https://github.com/advisories/GHSA-h694-7cp9-m8p3 that the fix for that advisory does not cover: it does not require the inner call to be served from an existing entry, and it does not depend on a slow cache handler.

  ### References

  - https://github.com/vercel/next.js/security/advisories/GHSA-vc7v-qv4w-wrv8
- https://nvd.nist.gov/vuln/detail/CVE-2026-119351
- https://github.com/vercel/next.js/commit/80c96ede21798d4ad54da12fe50d5b00a09b06e3
- https://github.com/vercel/next.js/releases/tag/v16.4.5
- https://nextjs.org/blog/november-2026-security-release
- https://github.com/advisories/GHSA-vc7v-qv4w-wrv8

---
  
## #204 – Next.js: Information disclosure across root params when a 'use cache' function is called through unstable_cache()

  | Field | Value |
  |---|---|
  | Severity | **medium** (CVSS 0) |
  | Package | `next` (npm) |
  | Manifest | `ocss-frontend/package-lock.json` |
  | Vulnerable range | `>= 16.3.0, <= 16.4.4` |
  | Fixed in | `16.4.5` |
  | GHSA / CVE | GHSA-mfr8-8qww-v76h / CVE-2026-119790 |
  | Alert | https://github.com/CommerceExperts/open-commerce-search/security/dependabot/204 |

  ### Description

  Next.js applications with `'use cache'` can disclose cached data across root params when the same `'use cache'` function is called both directly during rendering and through `unstable_cache()`, and that function reads a root param. Root params are route parameters of the root layout, and applications commonly use them to scope data, for example per locale.

During a cold process start, a cross-request deduplication race allowed an `unstable_cache()` call to join the in-flight fill of a concurrent direct call and receive its result, bypassing the root param check that would normally reject it. `unstable_cache()` then stored that result under a cache key without root params, so subsequent requests for other root param values received the same entry until it is revalidated or evicted. Cached data produced for one root param value is returned to requests for other values.

Exploitation requires the `unstable_cache()` request to arrive while the function's first fill after a process start is still in flight. Outside this race, the nesting already throws an error: `'use cache' inside unstable_cache() is unsupported`, and avoiding it is a complete workaround.

  ### References

  - https://github.com/vercel/next.js/security/advisories/GHSA-mfr8-8qww-v76h
- https://github.com/vercel/next.js/commit/d605874e5a4b8b6b7dca1b6e07bcabb44d0e2e5b
- https://github.com/vercel/next.js/releases/tag/v16.4.5
- https://nextjs.org/blog/november-2026-security-release
- https://github.com/advisories/GHSA-mfr8-8qww-v76h

---
  
## #202 – Next.js: Unauthenticated Remote Code Execution in `use cache` functions returning typed arrays

  | Field | Value |
  |---|---|
  | Severity | **critical** (CVSS 0) |
  | Package | `next` (npm) |
  | Manifest | `ocss-frontend/package-lock.json` |
  | Vulnerable range | `>= 16.0.0, <= 16.4.0` |
  | Fixed in | `16.4.1` |
  | GHSA / CVE | GHSA-673q-mjm6-r5xr / – |
  | Alert | https://github.com/CommerceExperts/open-commerce-search/security/dependabot/202 |

  ### Description

  ## Impact

A vulnerability in applications using App router with Cache Component can lead to remote code execution. The application needs to have a `use cache` function that returns multiple typed arrays.

## Workaround

There is no known workaround for affected applications with such `use cache` functions. You should upgrade immediately even if your application does not have similar functions.

  ### References

  - https://github.com/vercel/next.js/security/advisories/GHSA-673q-mjm6-r5xr
- https://github.com/vercel/next.js/commit/a4cea6aec5da89d116b8960e113189cf51745d2f
- https://github.com/vercel/next.js/releases/tag/v16.4.1
- https://github.com/advisories/GHSA-673q-mjm6-r5xr

---
  
## #201 – Next.js: Denial of Service in App Router using Server Actions

  | Field | Value |
  |---|---|
  | Severity | **high** (CVSS 0) |
  | Package | `next` (npm) |
  | Manifest | `ocss-frontend/package-lock.json` |
  | Vulnerable range | `>= 16.0.0, <= 16.4.0` |
  | Fixed in | `16.4.1` |
  | GHSA / CVE | GHSA-p3m5-59mp-jv5r / CVE-2026-94482 |
  | Alert | https://github.com/CommerceExperts/open-commerce-search/security/dependabot/201 |

  ### Description

  ## Impact

Crafted requests targeting Next.js applications using App Router with at least one Server Action can lead to excessive CPU usage blocking processing of further requests in the same process.

## Workarounds

No workaround exists besides upgrading. Applications using Pages Router or not using Server Actions are not vulnerable.

  ### References

  - https://github.com/vercel/next.js/security/advisories/GHSA-p3m5-59mp-jv5r
- https://github.com/vercel/next.js/releases/tag/v15.5.28
- https://github.com/vercel/next.js/releases/tag/v16.4.1
- https://github.com/advisories/GHSA-p3m5-59mp-jv5r

---
  
## #200 – Next.js: Unauthenticated Remote Code Execution in Image Optimization API when SVG files are used

  | Field | Value |
  |---|---|
  | Severity | **critical** (CVSS 0) |
  | Package | `next` (npm) |
  | Manifest | `ocss-frontend/package-lock.json` |
  | Vulnerable range | `>= 16.0.0, <= 16.4.0` |
  | Fixed in | `16.4.1` |
  | GHSA / CVE | GHSA-2464-fhr4-w9xw / – |
  | Alert | https://github.com/CommerceExperts/open-commerce-search/security/dependabot/200 |

  ### Description

  ## Impact

A memory-related vulnerability has been discovered in an upstream library used for Image Optimization can lead to possible remote code execution (RCE) when Next.js runs on glibc-based Linux.

## Workaround

Ensure the version of `sharp` used by Next.js is greater than or equal to `0.35.5`. Fresh installs automatically get a fixed version of `sharp`.
Upgrading Next.js to the patched versions will ensure package managers automatically provide a fixed version of `sharp` to Next.js.

  ### References

  - https://github.com/vercel/next.js/security/advisories/GHSA-2464-fhr4-w9xw
- https://nvd.nist.gov/vuln/detail/CVE-2026-96889
- https://github.com/vercel/next.js/commit/5e3b687b5edb868b064bdc058d768a7021e7f6ad
- https://github.com/vercel/next.js/commit/9571ec899f063df6533351bec390ccb2cc0af6a3
- https://github.com/vercel/next.js/releases/tag/v15.5.28
- https://github.com/vercel/next.js/releases/tag/v16.4.1
- https://github.com/advisories/GHSA-2464-fhr4-w9xw

---
  
## #199 – Zod can exhaust memory while validating oversized constrained collections

  | Field | Value |
  |---|---|
  | Severity | **high** (CVSS 7.5) |
  | Package | `zod` (npm) |
  | Manifest | `ocss-frontend/package.json` |
  | Vulnerable range | `< 4.6.6` |
  | Fixed in | `4.6.6` |
  | GHSA / CVE | GHSA-mrhx-c7xc-m3w5 / CVE-2023-54404 |
  | Alert | https://github.com/CommerceExperts/open-commerce-search/security/dependabot/199 |

  ### Description

  Zod schema-validation library through 4.6.5 contains an uncontrolled resource consumption vulnerability that allows attackers to exhaust memory by submitting a large array to an application using an array schema without a length constraint. Attackers can exploit the handleArrayResult parse logic in $ZodArray, which accumulates every validation issue for each failing element with no cap or early termination, causing the process to allocate excessive issue objects and crash due to out-of-memory conditions.

  ### References

  - https://nvd.nist.gov/vuln/detail/CVE-2023-54404
- https://github.com/colinhacks/zod/issues/1872
- https://github.com/colinhacks/zod/pull/6475
- https://www.vulncheck.com/advisories/zod-uncontrolled-resource-consumption-via-array-validation
- https://github.com/colinhacks/zod/pull/6652
- https://github.com/colinhacks/zod/commit/a0ebf970f2d752e5f58527cd2942ff48be4f46bd
- https://github.com/advisories/GHSA-mrhx-c7xc-m3w5

---
  
## #198 – Apache Log4j API: Improper encoding of non-finite floating-point values during MapMessage JSON serialization

  | Field | Value |
  |---|---|
  | Severity | **medium** (CVSS 0) |
  | Package | `org.apache.logging.log4j:log4j-api` (maven) |
  | Manifest | `pom.xml` |
  | Vulnerable range | `>= 2.13.1, < 2.25.5` |
  | Fixed in | `2.25.5` |
  | GHSA / CVE | GHSA-qv9r-c865-cp47 / CVE-2026-49844 |
  | Alert | https://github.com/CommerceExperts/open-commerce-search/security/dependabot/198 |

  ### Description

  Improper encoding of non-finite floating-point values during MapMessage JSON serialization in Apache Log4j API produces output that is not valid JSON. This issue affects Apache Log4j API versions 2.13.1 through 2.25.4 and version 2.26.0.

The fix for CVE-2026-34481 did not cover all code paths: when a MapMessage contains a non-finite IEEE 754 value (NaN, Infinity, or -Infinity), MapMessage.asJson() emits the corresponding bare token. RFC 8259 does not permit these tokens, so a conformant parser rejects the resulting document.

The defect is reachable only when both of the following conditions hold:

  *  The application uses the  message resolver https://logging.apache.org/log4j/2.x/manual/json-template-layout.html#event-template-resolver-message  of JsonTemplateLayout or any other layout that relies on MapMessage.asJson() or MapMessage.getFormattedMessage(new String[]{"JSON"}).
  *  The application logs a MapMessage that contains an attacker-controlled floating-point value.


An attacker who can supply a non-finite value can cause the affected layout to emit malformed JSON, which may corrupt the enclosing log record or disrupt downstream log ingestion and parsing.

Users are advised to upgrade to Apache Log4j API 2.25.5 or 2.26.1, both of which emit RFC 8259-compliant JSON for non-finite values.

  ### References

  - https://nvd.nist.gov/vuln/detail/CVE-2026-49844
- https://github.com/apache/logging-log4j2/pull/4163
- https://logging.apache.org/cyclonedx/vdr.xml
- https://logging.apache.org/log4j/2.x/manual/json-template-layout.html#event-template-resolver-message
- https://logging.apache.org/security.html#CVE-2026-49844
- https://github.com/apache/logging-log4j2/commit/19edb23e162d6c728a8c2221a240037d389ed300
- https://github.com/apache/logging-log4j2/commit/feadf8eb0b4acb6ddfa4c0ab2bbc6d88b8e12d82
- https://github.com/apache/logging-log4j2/releases/tag/rel/2.25.5
- https://github.com/apache/logging-log4j2/releases/tag/rel/2.26.1
- https://github.com/advisories/GHSA-qv9r-c865-cp47

---
  
## #173 – Apache HttpComponents Client: Connection Leak on Content-Encoding Decode Error Leads to Pool Exhaustion DoS

  | Field | Value |
  |---|---|
  | Severity | **medium** (CVSS 5.3) |
  | Package | `org.apache.httpcomponents.client5:httpclient5` (maven) |
  | Manifest | `indexer-service/pom.xml` |
  | Vulnerable range | `>= 5.0-alpha1, < 5.6.3` |
  | Fixed in | `5.6.3` |
  | GHSA / CVE | GHSA-hjcp-jmpx-g3qm / CVE-2026-64607 |
  | Alert | https://github.com/CommerceExperts/open-commerce-search/security/dependabot/173 |

  ### Description

  HttpClient based on the classic i/o model fails to correctly release the underlying connection back to the connection manager if it encounters an invalid or unsupported `Content-Encoding` header value in the response message. Please note this defect does not affect HttpClient based on the async i/o model.

This issue affects Apache HttpComponents Client: from 5.0-alpha1 through 5.6.2.

  ### References

  - https://nvd.nist.gov/vuln/detail/CVE-2026-64607
- https://lists.apache.org/thread/qqfzo3fqcdk4l5496vz95ppvl4ty511q
- https://github.com/apache/httpcomponents-client/commit/55733f4121f7ba26ddf04fe12739d9c15962cb94
- https://github.com/apache/httpcomponents-client/commit/ebac9512f555c4a355cad3f59ef2db69b597cc97
- https://github.com/apache/httpcomponents-client/releases/tag/rel/v5.6.3
- https://github.com/apache/httpcomponents-client/releases/tag/rel/v5.7-alpha1
- http://www.openwall.com/lists/oss-security/2026/08/13/5
- https://github.com/advisories/GHSA-hjcp-jmpx-g3qm

---
  
