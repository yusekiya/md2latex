# Conversion specification (authoritative)

This is the canonical Markdown → LaTeX grammar mapping implemented by
`scripts/md2latex.py`. It is self-contained so the skill works after the
original development `instruction/` directory is removed.

General principles:

- The Markdown source is never modified.
- Only **grammar** is translated; the author's wording is preserved verbatim.
- Deterministic parts are done by the script; semantic parts (label names,
  cross-references, captions) are reported as hints for the agent to finish.

## Scope of conversion

- Only the content **from the first H1 (`# `) line downward** is converted.
  Anything above the first H1 (including the YAML frontmatter) is dropped.
- The H1 text becomes the document title (`\title{...}`).

## Directory input (multiple files)

When the input is a directory, every `*.md` **directly** inside it (not in
subdirectories; dot-files skipped) is merged into one `<dirname>.tex`:

- **Order**: natural filename order — digit runs compare numerically, so
  `1_intro.md`, `2_method.md`, `10_conclusion.md` (not `10_` before `2_`).
- **Headings shift down one level**: each file's H1 → `\section`, H2 →
  `\subsection`, H3 → `\subsubsection`, … (capped at `\subparagraph`). A file
  with no H1 is included without a section heading (hint).
- **Abstract file**: the file whose name, after an optional leading number and
  separators, is `abstract` (case-insensitive; e.g. `00_abstract.md`,
  `abstract.md`) — or the one given with `--abstract FILE`. Its body becomes
  `\begin{abstract} … \end{abstract}` right after `\maketitle`, and **its H1
  becomes the document title**. More than one candidate is an error.
- **No abstract file** → `\title{title}` stays as the template placeholder and
  a hint asks for the title (never invented).
- **Template selection** uses the union of all files' frontmatter tags and the
  merged body text.
- Equation/figure/table numbering is global across files. A `\tag{N}` that
  repeats (each file restarting at 1) gets a suffixed label: `eq:eq1`,
  `eq:eq1_2`, …. Hints and reference candidates are prefixed with the source
  file name (`[2_method.md]`, `2_method.md:15`).
- Reference notes (see *Citations*) that sit in the same directory are
  **not** merged as chapters.

## Template selection

Selection is data-driven and extensible (`TAG_RULES` table in the script):

1. If the frontmatter `tags:` list contains a mapped tag, use its template.
   Currently: `lecture/exercise` → `exercise`. Add rows to extend.
2. Otherwise, if the body is Japanese → `general_jp`.
3. Otherwise → `general_en`.

Language is detected by comparing kana+kanji vs. Latin-letter counts.

| template     | document class | engine (latexmkrc) |
| :----------- | :------------- | :----------------- |
| `general_jp` | `ltjsarticle`  | LuaLaTeX (`pdf_mode=4`) |
| `exercise`   | `ltjsarticle`  | LuaLaTeX (`pdf_mode=4`) |
| `general_en` | `scrartcl`     | pdfLaTeX (`pdf_mode=1`) |

## Headings

| Markdown | LaTeX |
| :------- | :---- |
| `# Title` (first) | `\title{Title}` |
| `## X`   | `\section{X}` |
| `### X`  | `\subsection{X}` |
| `#### X` | `\subsubsection{X}` |
| `##### X`| `\paragraph{X}` |
| `###### X`| `\subparagraph{X}` |

## Display math (`$$ … $$`)

- Plain content → wrap in `equation`:

  ```
  $$
  f(x) = \sin \theta
  $$
  ```
  →
  ```latex
  \begin{equation}
    f(x) = \sin \theta
  \end{equation}
  ```

- Content that already opens with a display environment (`align`, `gather`,
  `alignat`, `multline`, …) → keep the environment, drop the `$$` fence, and strip the
  trailing `\\` on the last row:

  ```
  $$
  \begin{align}
  f(x) &= \sin \theta \tag{1} \\
  g(x) &= \cos \theta \\
  \end{align}
  $$
  ```
  →
  ```latex
  \begin{align}
    f(x) &= \sin \theta \label{eq:eq1} \\
    g(x) &= \cos \theta
  \end{align}
  ```

- Content that opens with a **math-mode-only** environment (`aligned`,
  `gathered`, `split`, `cases`, `pmatrix`, `array`, … — anything not in the
  list below, including user-defined ones) → wrap in `equation` (emitting it
  bare would be a LaTeX error); the trailing `\\` on its last row is stripped
  the same way:

  ```
  $$
  \begin{aligned}
  x &= 1 \\
  y &= 2 \\
  \end{aligned} \tag{2}
  $$
  ```
  →
  ```latex
  \begin{equation}
    \begin{aligned}
      x &= 1 \\
      y &= 2
    \end{aligned} \label{eq:eq2}
  \end{equation}
  ```

  Kept as-is (display environments, also starred): `equation`, `align`,
  `alignat`, `gather`, `multline`, `flalign`, `eqnarray`, and `subequations`
  (`DISPLAY_MATH_ENVS` in the script).
- `\tag{N}` → `\label{eq:eqN}` (placeholder; the agent may rename it to a
  semantic label such as `eq:sin_function`).
- Inline math `$ … $` is unchanged (identical in LaTeX).

## Blank lines & paragraph structure

In LaTeX a blank line starts a new (indented) paragraph, so blank lines are not
cosmetic. The converter reproduces the source's paragraph structure rather than
padding every block:

- Between ordinary blocks, a blank line is emitted **only where the source had
  one**; adjacent blocks stay tight (single newline, same paragraph).
- A **display-math environment is always tight** with its neighbours (no blank
  line before/after), so an equation embedded in running text does not split the
  surrounding paragraph. Markdown usually requires blank lines around `$$`; those
  are intentionally dropped.
- `<span></span>` on its own line is an **explicit blank-line marker** (authors
  use it, e.g. in Obsidian, to force a paragraph break). It is rendered as a kept
  blank line — never as literal text — and overrides math tightness, so it is the
  way to force a paragraph break right after an equation.

## One sentence per line

Prose is laid out **one sentence per line** in the `.tex`: ordinary paragraphs,
the abstract, paragraphs inside callouts, and figure/table captions. Everything
else keeps the source line layout — `quote` (plain blockquotes), lists, tables,
exercise `subproblems` (marker text and the paragraphs belonging to an item),
math and code. Only the source layout changes, not the typeset result (one
exception below).

1. **Join** the paragraph's lines into one, mirroring what TeX does with a line
   break: nothing when the line ends in a Japanese character — closing braces
   skipped, so `\textbf{太字}`⏎`の` and `\footnote{注．}`⏎`も` join tight, as
   LuaTeX-ja drops those line breaks — a single space otherwise
   (`\textbf{x}`⏎`の` → `\textbf{x} の`). A line ending in `\\` keeps its line
   break.
2. **Split** after a sentence terminator, taking along any closing quotes
   (`”` `’` `"` `'`) and a `\footnote{…}` right after it:
   - Japanese `。．！？` — always (the inserted line break is ignored by
     LuaTeX-ja), except before `~`. Whitespace after the terminator is dropped:
     an explicit space after a Japanese terminator (`である． This`) is the one
     case where the typeset spacing changes (negligibly);
   - English `.!?` — only where whitespace already followed (so the line break
     is the same space to TeX), the next sentence does not start lower-case, and
     the word before `.` is not an abbreviation (`e.g.`, `i.e.`, `cf.`, `vs.`,
     `et al.`, `Eq.`, `Fig.`, `Ref.`, `Sec.`, … — `EN_ABBREVIATIONS`) or a single
     capital initial (`J. Smith`).
3. **Never split** inside braces (`\footnote{…}`, `\texttt{…}`, `\href{…}`,
   `\cite{…}`, …), inline math (`$…$`, `\(…\)`) or brackets `（…）` `「…」`
   `(…)` (a parenthetical or quoted sentence belongs to the enclosing one).

| Markdown | LaTeX |
| :------- | :---- |
| `これは例である．Markdown では行を`⏎`折り返す．` | `これは例である．`⏎`Markdown では行を折り返す．` |
| `補足（詳細は付録．）を参照する．次に` | `補足（詳細は付録．）を参照する．`⏎`次に` |
| `It wraps. See Eq. (1) and`⏎`Fig. 2. Done.` | `It wraps.`⏎`See Eq. (1) and Fig. 2.`⏎`Done.` |
| `It ends.^[A note. Two.] Then more.` | `It ends.\footnote{A note. Two.}`⏎`Then more.` |

## Indentation of environments

Every line inside an environment is indented by **two spaces per nesting
level**, counted from the `\begin{…}` / `\end{…}` pairs. This applies to all
environments in the generated part (abstract + body) — those the converter
emits (`equation`, `figure`, `table`, `tabular`, lists, callouts, `quote`,
`subproblems`, …) and those the author wrote inside `$$ … $$` (`align`,
`aligned`, `cases`, `pmatrix`, …):

```latex
\begin{equation}
  f(x) =
  \begin{cases}
    1 & x > 0 \\
    0 & \text{otherwise}
  \end{cases}
\end{equation}
```

- The indentation is **recomputed**, not added: any leading whitespace from the
  source (or within math) is replaced by the depth-based indent. Leading
  whitespace is insignificant in LaTeX, so the typeset result is unchanged.
  Blank lines stay empty.
- **`verbatim` is exempt**: its body and its `\end{verbatim}` line are copied
  unchanged at column 0 (spaces before `\end{verbatim}` would print as an extra
  line); only the `\begin{verbatim}` line is indented.
- Text after an unescaped `%` is a comment and is not counted.
- The template's own lines (preamble, `\begin{document}`) are not touched; the
  body starts at column 0.

## Tables

A blockquote **immediately above** a pipe table is its caption (the leading
`表N` / `図N` / `Table N` / `Figure N` label word is stripped; the text is laid
out one sentence per line, see *One sentence per line*).
Column alignment: `:---:` → `c`, `:---` → `l`, `---:` → `r`.

```
> 表1 テーブルの例．
> この場合は中央揃えとなっている．

| a     | b     |
| :---: | :---: |
| 1     | 2     |
| 3     | 4     |
```
→
```latex
\begin{table}[h]
  \centering
  \caption{テーブルの例．
  この場合は中央揃えとなっている．}
  \label{table:table1}
  \begin{tabular}{ cc }
    \hline
    a & b \\
    \hline
    1 & 2 \\
    3 & 4 \\
    \hline
  \end{tabular}
\end{table}
```

## Figures

Obsidian embeds `![[file.ext#…|alt]]` and Markdown images `![alt](path)` become
a `figure`. A blockquote **immediately below** the image is its caption.

```
![[file.pdf#page=1&rect=5,3,219,177&width=300|fig_ans_1-1d, p.1]]

> 図1 図のキャプション．
> 図の説明文．
```
→
```latex
\begin{figure}[h]
  \centering
  \includegraphics[width=0.65\linewidth]{file.pdf}
  \caption{図のキャプション．
  図の説明文．}
  \label{fig:fig1}
\end{figure}
```

**Captions are optional.** When there is no adjacent blockquote, the caption is
left empty: `\caption{}` (never invent caption text).

### Figure files are copied

Each referenced image file is **copied next to the generated `.tex`** (the
output directory) and `\includegraphics` points at the copy, so the LaTeX
source directory is self-contained. `--figdir DIR` (relative to the output
directory) puts the copies in a subdirectory instead, e.g. `--figdir figs` →
`\includegraphics{figs/plot.png}`.

- Lookup: a Markdown image path `![](a/b.png)` is relative to the note
  (URL-encoded `%20` decoded); an Obsidian embed `![[b.png]]` is tried next to
  the note, then anywhere in the vault by file name (see *Vault*).
- Whitespace and `# % & { } ~ $ ^ \` in the file name are replaced with `_`
  (`Pasted image 1.png` → `Pasted_image_1.png`); two different files with the
  same name get `_2`, `_3`, …; each change is reported as a hint.
- The same source file referenced twice is copied once.
- A file that cannot be found (or a remote URL) keeps its original path and is
  reported; nothing is fabricated.

## Citations (Obsidian wikilinks → BibTeX)

A wikilink `[[Note]]` (also `[[Note|alias]]`, `[[Note#heading]]`,
`[[dir/Note]]`) whose target note contains a fenced code block with language
`bibtex` or `bib` is a **citation**:

````
Prior work [[Smith2020]], [[山田2021|山田ら]] showed …
````
→
```latex
Prior work \cite{smith2020,yamada2021} showed …
```

- The cite key is the key of the **first** `@type{key, …}` record in the note
  (a note with several records → first one, plus a hint).
- Citations separated only by whitespace and/or one comma (`,` `，` `、`) are
  merged into a single `\cite{a,b}`.
- Square brackets — escaped `\[ … \]` (the usual Obsidian form, since bare
  brackets read as a link) or bare — that enclose **only** citations are
  dropped, since `\cite` prints its own brackets (keeping them would typeset
  `[[1]]`): `\[[[Smith2020]]\]` → `\cite{smith2020}`,
  `\[[[Smith2020]], [[山田2021]]\]` → `\cite{smith2020,yamada2021}`. Brackets
  that also hold other text (`\[see [[Smith2020]]\]` → `{[}see
  \cite{smith2020}{]}`), an unresolved wikilink, or are followed by `(` (a
  Markdown link's text) are kept.
- Every cited record is written to `<basename>.bib` **once** (deduplicated by
  key, case-insensitive). If the `.bib` already exists its content is kept
  verbatim and only keys not yet present are appended (an existing key is not
  overwritten, even if the note's record changed). The same key with different
  content in two notes → first one kept, hint.
- When anything is cited, `\bibliographystyle{unsrt}` and
  `\bibliography{<basename>}` are added before `\end{document}` (`BIB_STYLE`
  in the script; the bundled `latexmkrc` already runs BibTeX).
- Any other wikilink (note not found, or no BibTeX block) is left as literal
  text and reported as a hint.

### Non-breaking space before references

`\cite`, `\ref` and `\eqref` (generated or written in the source) are tied to
the character before them with `~`, so a line never breaks in between. Any
whitespace there is replaced — including the newline of a wrapped Markdown line
inside a paragraph, which pulls the reference up onto the previous line:

| Markdown | LaTeX |
| :------- | :---- |
| `盛んである [[Smith2020]]．` | `盛んである~\cite{smith2020}．` |
| `先行研究`⏎`[[Smith2020]] による` | `先行研究~\cite{smith2020} による` |
| `Table \ref{table:t1}` | `Table~\ref{table:t1}` |

No `~` is added at the start of a text span (`\item \cite{…}`), after an
opening bracket (`( [ { （ ［ ｛ 「 『 【 〔 〈 《`: `式(\ref{…})`,
`\footnote{\cite{…}}`), after an existing `~`, after a backslash (`\\`), or
after `第` (`第\ref{sec:…}節`, spaced by LuaTeX-ja itself). Math and code are
not affected.

### Vault

Wikilinks and Obsidian embeds are resolved like Obsidian does: relative to the
linking note first, then anywhere under the vault root by file name
(case-insensitive; a `dir/name` link must match as a path suffix; the shallowest
match wins). The vault root is the nearest ancestor of the input holding an
`.obsidian/` folder, else the input's directory; `--vault DIR` overrides it.

## Cross-references

The script does **not** rewrite prose references (to avoid false positives); it
lists candidates as hints. The agent rewrites them:

- Equation refs (e.g. `式(1)`, `ベクトル(3)`) → `\eqref{eq:…}`.
- Figure / table refs (e.g. `図1`, `表1`) → `\ref{fig:…}` / `\ref{table:…}`.
- Section refs (e.g. `第2節`) → add `\label{sec:…}` to the section, then `\ref`.
- Label prefixes by kind: section `sec:`, equation `eq:`, figure `fig:`, table `table:`.
- **Always put a non-breaking space `~` between the leading reference word and
  the macro**, so the word and number never split across a line break:
  `式~\eqref{eq:…}`, `図~\ref{fig:…}`, `表~\ref{table:…}`,
  `Eq.~\eqref{eq:…}`, `Fig.~\ref{fig:…}`, `Table~\ref{table:…}`. (When the number
  is embedded in a word with no leading label, e.g. `第2節` → `第\ref{sec:…}節`,
  there is no `~` to add.)

## Callouts (Obsidian) → theorem / box environments

A blockquote whose first line is `[!type]` (optionally `[!type]+` / `[!type]-`,
optionally followed by a title) is an **Obsidian callout**, not a quote/caption.
The callout body is full Markdown and is converted recursively (math, lists,
decoration, …).

The `general_jp` / `general_en` templates define the target environments in
their `config.tex`. Mapping (tables `CALLOUT_THEOREM_MAP` / `CALLOUT_BOX_ENVS` /
`CALLOUT_PLAIN_ENVS` at the top of the script):

- **Theorem-like types** → `\begin{callout}[{Title}]{env} … \end{callout}`
  (the optional `[{Title}]` is omitted when the callout has no title):

  | callout type | env | callout type | env |
  | :--- | :-- | :--- | :-- |
  | `[!theorem]` | `thm` | `[!assumption]` | `asm` |
  | `[!lemma]` | `lem` | `[!definition]` | `dfn` |
  | `[!proposition]` | `prop` | `[!remark]` | `rem` |
  | `[!corollary]` | `cor` | `[!exercise]` | `exc` |
  | `[!conjecture]` | `conj` | `[!exercise-b]` | `excb` |
  | `[!law]` | `law` | | |

  The **numbered** environments are used; switch to the starred variant
  (`thm*`, …) by hand if numbering is unwanted. `law` requires a title; a
  title-less `[!law]` is emitted as `[{}]` and flagged as a hint.

  `[!exercise]` (`exc`) is **run-in** and **ignores its title** — the heading is
  just “練習問題 N.M” / “Exercise N.M” followed by the body on the same line.
  `[!exercise-b]` (`excb`) is the **line-break** variant: it shows the optional
  title (“練習問題 N.M: Title”) and breaks before the body, like `thm`. Both
  share the same counter, so mixing them keeps one consecutive numbering.

- **Box types** → the standalone box environments:
  `[!objective]` → `objective`, `[!summary]` → `summary`, `[!info]` → `info`
  (`objective`/`summary` fall back to their default titles when none is given).

- **Run-in solution** → `[!solution]` (alias `[!sol]`) → `\begin{sol} …
  \end{sol}`, a non-boxed run-in environment (bold head “解” / “Solution.”, no
  number, no box). The callout **title maps to the heading override**, so
  `> [!solution] 略解` → `\begin{sol}[略解] … \end{sol}`. The `sol` environment
  is meant to sit inside an `[!exercise]` callout (nested) but works anywhere.

- **Unknown types** (e.g. `[!note]`) → an `info` box with the author's title
  preserved; a hint is emitted so the agent can pick a better environment.

Example:

```
> [!theorem] コーシー・シュワルツの不等式
> 任意のベクトルに対して次が成り立つ．
> $$
> |\braket{a, b}|^2 \le \braket{a, a} \braket{b, b}
> $$
```
→
```latex
\begin{callout}[{コーシー・シュワルツの不等式}]{thm}
  任意のベクトルに対して次が成り立つ．
  \begin{equation}
    |\braket{a, b}|^2 \le \braket{a, a} \braket{b, b}
  \end{equation}
\end{callout}
```

A solution nested inside an exercise (callouts convert recursively):

```
> [!exercise]
> $1+1$ を計算せよ．
> > [!solution]
> > $2$ である．
```
→
```latex
\begin{callout}{exc}
  $1+1$ を計算せよ．
  \begin{sol}
    $2$ である．
  \end{sol}
\end{callout}
```

The `exercise` template has no callout environments: a callout there degrades
to a `quote` (title kept as a bold lead line) and a hint is emitted. (Both
`exc` and `sol` live in `general_jp` / `general_en`'s `config.tex`, so a
`[!solution]` in the `exercise` template likewise degrades to a `quote`.)

## Footnotes

| Markdown | LaTeX |
| :------- | :---- |
| `文章^[これは脚注です．]．` | `文章\footnote{これは脚注です．}．` |
| `sentence.\footnote{Here is a footnote.}` | unchanged (already LaTeX) |

## Inline decoration & other standard grammar

| Markdown | LaTeX |
| :------- | :---- |
| `**bold**` / `__bold__` | `\textbf{bold}` |
| `_italic_` / `*italic*` | `\textit{italic}` |
| `file_name`, `a * b * c` | unchanged (`file\_name`; not emphasis) |
| `` `code` `` | `\texttt{code}` (specials escaped) |
| `[text](url)` | `\href{url}{text}` (script injects `hyperref` when used) |
| ` ``` fenced ``` ` | `verbatim` environment |
| `- ` / `* ` list | `itemize` (nesting preserved) |
| `1. ` list | `enumerate` |
| blockquote (not a caption) | `quote` environment |

Inline grammar is converted per **block**, not per line: emphasis, links and
footnotes may span the soft line breaks of a paragraph, caption, list item or
quote. As in CommonMark, emphasis content must not start or end with
whitespace, and `_` never opens or closes emphasis inside an ASCII word, so a
stray `*`/`_` does not pair with one on another line.

List items written over several lines (continuation lines indented under the
item) become one `\item` line, joined like a paragraph (no space after a
Japanese character); they are not split into sentences.

Decoration/escaping is **not** applied inside math or code. In prose, only the
LaTeX specials `% & # _` are escaped (kept minimal so math/commands are not
broken); other special characters needing escaping are surfaced via hints.

### Markdown backslash escapes

In prose, `\` + an ASCII punctuation character (CommonMark escapes) becomes
that **literal character**, as Obsidian displays it — never the LaTeX command
of the same spelling (`\[` would open display math, `\'` an accent, `\-` a
hyphenation point):

| Markdown | LaTeX |
| :------- | :---- |
| `\[` `\]` | `{[}` `{]}` (braced so never read as an optional argument) |
| `\_` `\#` `\%` `\&` `\$` `\{` `\}` | `\_` `\#` `\%` `\&` `\$` `\{` `\}` |
| `` \` `` `\~` `\^` `\|` `\<` `\>` | `\textasciigrave{}` `\textasciitilde{}` `\textasciicircum{}` `\textbar{}` `\textless{}` `\textgreater{}` |
| `\*` `\-` `\(` `\'` `\,` … (other punctuation) | the character itself |
| `\\` | `\\` unchanged (LaTeX line break) |

- Math and inline code are protected first, so `$\{x\}$` is untouched.
- An escaped `\$` never opens inline math (`\$5 and \$6` stays prose).
- Consequence: LaTeX accent/spacing commands written directly in prose
  (`\'e`, `\,`) are not passed through; write them as Unicode or inside math.

## exercise template: subproblems

Within the `exercise` template, a `**(x)**` marker starts a `subproblems` list.
The group runs from the first marker to the **next heading (section) or EOF**;
every block in between belongs to a subproblem, not just the marker paragraph.
Each `\item` is the marker's own text **plus all following blocks up to the next
marker** — display math, continuation paragraphs, nested lists, figures, tables.
A line-leading `**(x)**` always starts a new block, so markers need no
surrounding blank line.

```
## 問題タイトル
問題文．

**(a)** 同次方程式
$$
\ddot{x}+\frac{c}{m}\dot{x}=0
$$
の一般解を示せ．
**(b)** 値を設定し
1. ケース1
2. ケース2
についてグラフを描け．
```
→
```latex
\section{問題タイトル}
問題文．

\begin{subproblems}
  \item 同次方程式
  \begin{equation}
    \ddot{x}+\frac{c}{m}\dot{x}=0
  \end{equation}
  の一般解を示せ．
  \item 値を設定し
  \begin{enumerate}
    \item ケース1
    \item ケース2
  \end{enumerate}
  についてグラフを描け．
\end{subproblems}
```

The intra-item spacing follows the same `_gap_sep` rule as top-level blocks
(display math stays tight against its surrounding prose). Section-intro prose or
figures that appear **before** the first marker stay outside the environment.

## Output

Into the current working directory (`--outdir` to change):

- `<basename>.tex` — the assembled document (template preamble + converted
  body). `<basename>` is the file stem, or the directory name for a directory
  input.
- `<basename>.bib` — cited BibTeX records (only when something is cited).
- Copies of the figure files (next to the `.tex`, or under `--figdir`).
- `latexmkrc` — from the chosen template, with its `@default_files` target
  rewritten from `main.tex` to `<basename>.tex`, so a bare `latexmk` (or
  `latexmk <basename>.tex`) builds the document.
- `config.tex` — the preamble settings (`\input{config}`), when the chosen
  template ships one (`general_jp` / `general_en`; `exercise` is single-file).
