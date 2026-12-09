# Spec rendering and CI performance

The renderer and shared list helpers now join Markdown fragments in one pass. Prior output was copied repeatedly while adding rows. Output order, newlines and markup remain identical.

Five paired samples rendered a schema-valid synthetic spec containing large acceptance, evaluation and risk sections. On Kujo 1.10.0 and Intel macOS, the median fell from 119.14 ms at baseline cd548f629dfdb59089217955dc0f4fa9ce9abf72 to 94.81 ms, a 20.4% reduction. All ten 306,997-byte rendered results matched exactly. Timing includes the renderer process and file read.

The pinned Kujo 1.1.0 passed 117 CLI checks and all 20 release gates. Documentation, shell completion, runtime and supply-chain parity passed.

Each CI platform now runs the 117-check CLI suite once through the release gate. The preceding standalone invocation ran the same suite with the same runtime. The release gate still fails the job when any of those checks fail.
