# Commits

- Write every commit message as a single line starting with `feat:`, `fix:`, `refac:`, `test:`, `docs:` or `chore:`, with no body or trailers.
- Never credit an AI assistant in commits or pull requests: no Co-Authored-By or "Generated with" lines.
- In commit messages and PR titles and descriptions, describe changes in plain English. Never use internal labels such as "Part 4" or "Step 4", or placeholders such as `$1`.


# Prose

- Applies to all prose in and around code: comments, docstrings, strings people read (such as help text and warning, error and log messages), READMEs and other docs, specs, handoffs, PR and issue text, and messages to me.
- Distill first: include only what the reader needs to understand or act. That includes why something was done and how the decision was reached, and an example when it makes a point clearer. Leave out what they already know, what the code or another document already says, and hedges.
- Then compress: use the fewest words that stay clear. When the two pull apart, lean slightly toward concision.
- No em dashes anywhere. American spelling.
- Docstrings: outside tests, public functions and methods (including `__init__`, not properties or other dunders) get full Google style with at most three lines of prose, and public classes get one line preferred, two at most. Modules get one line preferred, two at most; test modules get none. Each test function gets one line preferred, two at most, naming the mistake it catches. Anything else gets the same cap, only when the name and signature don't say enough.
- Comments: only what the code can't say, such as why, a constraint or a hazard; always where the obvious approach fails or a correct value looks wrong. Never restate the code.
- To refer to something documented elsewhere, name it in a few words and add its link, path or number; never a bare number or label.
- In code, comments and docstrings, name a check by what it checks. Never cite a numbered or lettered section, guard or option that isn't defined in the same file.
- For documents such as READMEs, specs, handoffs and issue text, reread the draft as its reader before handing it over, and cut what isn't needed, keeping every fact, number and caveat they need.
- Apply this to what you write or change; don't rewrite existing prose unless asked.
- A repository's own documented conventions override these defaults.

