# Report Format Reference

Use this template when writing the final research report. Adapt section count and titles to fit the material.

## Template

```markdown
# {Research Title}

*Research conducted: {YYYY-MM-DD}*
*Query: "{original user question}"*

---

## Executive Summary

{2-3 paragraphs synthesizing the most important findings across all research. Lead with the answer to the user's question. Highlight key themes, consensus views, and notable disagreements.}

## {Thematic Section 1 Title}

{Substantive content organized thematically (not by source). Every factual claim gets an inline citation [1]. Group related findings. Present evidence, then analysis.}

## {Thematic Section 2 Title}

{Continue with next theme. Cross-reference between sections where relevant.}

## {Additional Sections as Needed}

{Typically 3-6 thematic sections depending on topic breadth.}

## Key Findings

{Bulleted list of the 5-10 most important takeaways, each with citations:}

- {Finding} [1][4]
- {Finding} [2][7]
- ...

## Limitations & Open Questions

- {Topics where sources conflicted and no clear resolution was found}
- {Areas where no good sources were available}
- {Questions that emerged during research but weren't in original scope}

---

## Sources

| # | Title | URL | Local |
|---|-------|-----|-------|
| 1 | {Page title} | [{domain}]({full url}) | [md](sources/001-slug.md) \| [html](sources/001-slug.html) |
| 2 | {Page title} | [{domain}]({full url}) | [md](sources/002-slug.md) \| [html](sources/002-slug.html) |
| ... | ... | ... | ... |
```

## Guidelines

- **Citation density**: Aim for ~20 total citations spread across the report. Balance breadth (many sources) with depth (key sources cited multiple times).
- **Section structure**: Let the material determine the sections. Chronological, thematic, or problem/solution - whatever fits best.
- **Inline citations**: Use bracketed numbers `[1]` that map to the Sources table. Multiple citations: `[1][3][7]`.
- **Local links**: The Sources table links to locally archived copies in the `sources/` subdirectory.
- **Tone**: Analytical and objective. Present evidence first, then interpretation. Flag uncertainty explicitly.
- **Length**: Aim for 1500-3000 words for the body (excluding sources table). Longer for broader topics.
