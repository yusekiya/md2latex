---
tags:
  - note/general
---

# A General English Note

This is an English document, so the `general_en` template should be selected.
It uses **bold**, _italic_, and `inline code`.

## Mathematics

A display equation:

$$
\nabla \cdot \mathbf{E} = \frac{\rho}{\varepsilon_0}
$$

And a multi-line one:

$$
\begin{gather}
a = b \tag{1} \\
c = d
\end{gather}
$$

See Eq. (1) above. A footnote follows.\footnote{An existing LaTeX footnote.}

A math-mode-only environment opening the block is wrapped in `equation`:

$$
\begin{aligned}
x &= 1 \\
y &= 2 \\
\end{aligned} \tag{2}
$$

$$\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$$

and a starred display environment stays as-is:

$$
\begin{align*}
p &= q
\end{align*}
$$

Nested math environments are indented by depth:

$$
f(x) =
\begin{cases}
\begin{aligned}
&1 \\
&2
\end{aligned} & x > 0 \\
0 & \text{otherwise}
\end{cases}
$$

## A table

> Table 1 Small values. The second
> sentence wraps onto the next line.

| Name  | Value |
| :---  | ----: |
| alpha | 1     |
| beta  | 2     |

As listed in Table \ref{table:table1}, values are small (see the
\eqref{eq:eq1} relation and the footnote^[Values as in Table \ref{table:table1}.]).

This paragraph is wrapped in the source. It has several sentences, e.g. this one, and
it cites Eq. (1) and Fig. 2 without splitting there. J. Smith et al. proposed it. Does a
question split? Yes! The value 3.14 stays intact, as do $x = 1. Y$ and `a. B`.
A sentence may end with a footnote.^[First note sentence. Second one.] Then the next starts.

Emphasis may **span a
line break**, but intraword underscores as in file_name_here stay literal and
a * b * c is not italic.

Percent signs like 50% and ampersands a & b are escaped in prose.
Markdown escapes print literally: \[note\], \*not italic\*, snake\_case, \#tag, \$5 and \$6, a\~b, x\^2, \`tick\`, but $\{x\}$ is math.

## Theorems and callouts

> [!definition] Inner product
> For vectors $a, b$ the inner product is
> $$
> \braket{a, b} = \sum_i a_i b_i
> $$

> [!theorem] Cauchy–Schwarz inequality
> For any vectors, $|\braket{a, b}|^2 \le \braket{a, a}\braket{b, b}$ holds.

> [!remark]
> An untitled remark with _italic_ text.

> [!corollary] List-first body
> - the body starts directly with a list
> - the head must still end its own line

> [!summary]
> A summary box using its default title.

> [!info] Extra information
> An info box with an explicit title. Code inside a box keeps its own layout:
>
> ```
> def f(x):
>     return x  # \begin{x} is literal here
> ```

## Exercises and solutions

> [!exercise]
> Compute $1 + 1$.
>
> > [!solution]
> > It is $2$.

> [!exercise]
> Solve $x^2 = 4$.
>
> > [!solution] Sketch
> > $x = \pm 2$.

> [!exercise-b] Triangle inequality
> Show that $|a + b| \le |a| + |b|$ for all real $a, b$.
>
> > [!solution]
> > Square both sides and compare.
