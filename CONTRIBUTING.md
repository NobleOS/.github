# Contributing to NobleOS

NobleOS is developed by IASoft (PVT) LTD. Its code is written by IASoft engineers working with Claude, Anthropic's AI model. Claude is the only AI that acts as an engineer: it designs changes and reviews them. Other models may do legwork for Claude, such as writing code to its brief, and every commit they helped with says so. Every change is reviewed by an IASoft engineer before it's merged.

We don't accept code pull requests from outside IASoft. You can still help a lot, in three ways.

## 1. Report bugs

Open an issue with the **Bug report** form. Say which build you used and what happened. Logs and screenshots help.

For a security problem, **don't open an issue**. Follow [SECURITY.md](SECURITY.md) instead.

## 2. Send test cases

The most valuable thing you can send us is a program that behaves differently on NobleOS than on Windows. Open an issue with the **Test case** form and include:
- a small program, or exact steps, that shows the difference;
- what Windows does (and which version);
- what NobleOS does.

An IASoft engineer turns it into an automated test, so the difference stays fixed once it's fixed. The commit that adds the test credits you with a `Test-case-by:` line.

Please write the test case yourself. Don't send anything copied or derived from leaked or otherwise non-public Microsoft source code. Describing how Windows behaves, from running it, is fine and is exactly what we want.

## 3. Improve the documentation

Pull requests that change only documentation are welcome: files under `docs/`, and `.md` files other than the policy files (`SECURITY.md`, `CONTRIBUTING.md`, `CODING_STYLE.md`, licences). A pull request that changes anything else is closed automatically, with a pointer to the issue forms.

Sign off each commit (`git commit -s`). This adds a `Signed-off-by:` line, which certifies the [Developer Certificate of Origin](https://developercertificate.org/): you wrote the change, or have the right to submit it. Your documentation is licensed under the same licence as the repository it goes into.

---

## For IASoft engineers

### Every change

- **Builds and passes the test gate.** No commit on `main` breaks the build or adds a test failure that isn't on the known-failures list.
- **Ships with tests and evidence:** a new or updated test, plus logs, or a comparison with real Windows where behaviour matters. Put the evidence in the pull request.
- **Is reviewed.** Once IASoft has two or more engineers on NobleOS, every pull request needs approval from an engineer who isn't its author. Until then, the author works through the pull request checklist and records the result in the description.
- **Is clean-room.** Use public documentation, published books, and black-box testing of Windows. Never use leaked or otherwise non-public Microsoft source code, and never ask Claude to reproduce Windows source code. Code that has been derived from such source must not be committed, even partly. See [Clean-room rules](#clean-room-rules).

### Clean-room rules

We keep reference copies of Windows (Windows 7, Windows 10) **only to observe how they behave and look**. These rules apply to IASoft engineers, to Claude, and to every model doing legwork for Claude; each agent brief that touches Windows behaviour or UI design repeats them.

Allowed:
- Running Windows, in a VM or on hardware, and comparing behaviour, output and API results with NobleOS.
- Writing test programs that run on both and record the differences.
- Looking at the Windows 7 interface to get a feel for it. NobleOS's look is designed and drawn from scratch from what we observe.
- Reading public documentation and published books. Our headers and code are still written by us, not copied from the Windows SDK.

Not allowed:
- Disassembling, decompiling, or stepping through the code of Windows binaries in a debugger.
- Patching Windows binaries.
- Copying or extracting anything from Windows into NobleOS: icons, bitmaps, themes, sounds, fonts, strings, dialogs or other resources.
- Leaked or otherwise non-public Microsoft source code or documents, or anything derived from them.

If you're unsure whether something is allowed, don't do it, and ask in the pull request or issue first.

### Working with Claude

- The engineer who runs a Claude session is accountable for what it produces, as if they had written it.
- Commits Claude wrote, fully or partly, carry `Co-Authored-By: Claude <model> <noreply@anthropic.com>`, naming the model. This is how the AI-Human-Map counts them. Leaving it out is treated like any other false record.
- Only Claude acts as an engineer. Claude may hand legwork, including writing code, to another model, and then reviews the result. Those commits also carry `Assisted-by: <model> (<tool>)`, for example `Assisted-by: Gemini 4 Hydrogen (agy)`. The AI-Human-Map counts their lines as Claude's and lists how many commits each model assisted with.
- Another model never appears as an author or `Co-Authored-By`; it's named only in `Assisted-by:`, next to Claude's trailer. CI rejects an `Assisted-by:` on a commit with no AI author or co-author, and any commit that names someone it doesn't recognise.

### Commits

Use the template in `.gitmessage` (`git config commit.template .gitmessage`):

```
[MODULE] Imperative summary, no full stop

Why the change was made, wrapped at 72 characters. What changed is in
the diff; the message explains the reason and anything surprising.

Fixes: #123
Test-case-by: Name <address>
Assisted-by: Gemini 4 Hydrogen (agy)
Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

- `MODULE` is the CMake module name in capitals, as in ReactOS history (`[NTOS:MM]`, `[KERNEL32]`, `[CONHOST]`).
- One logical change per commit. Keep reformatting and code changes in separate commits.
- **Mechanical commits** (renames, reformatting, scripted header changes) carry a `Mechanical:` trailer with the exact command that made them, run from the repository root. Each one is listed in `.git-blame-ignore-revs`, so `git blame` and the AI-Human-Map show the lines' real authors. CI reruns the command on the parent commit and checks that the result is identical.
- **Upstream cherry-picks** keep the original author and add `Upstream: reactos <hash>` (or `wine <hash>`).

### Branches and merging

- `main` is protected: changes land only through pull requests, with every required check green.
- Merge with **rebase merging**. Squash merges are disabled because they would merge Claude's and engineers' commits into one and lose who wrote what. Merge commits are disabled to keep history linear, which keeps bisecting simple across the four repositories.
- No force pushes to `main`, and `main` can't be deleted.
- Branch names: `<area>/<topic>`, for example `kernel/alpc-ports` or `ci/qemu-ovmf`.
- A change that touches more than one repository lands in dependency order (sdk → kernel → wine → nobleos). The submodule pins in `nobleos` are bumped in one commit.
