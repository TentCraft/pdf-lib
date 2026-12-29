---
paths:
  - "**/*.{vue,html,jsx,tsx,svelte,js,ts,mjs,py,php,mdx,cmp,component,page}"
---

# No inline styles

This applies to every file that produces markup: Vue, HTML, JSX, TSX, Svelte, templates, and JavaScript, TypeScript or Python that builds HTML.

- Do not write `style="..."`, `:style="..."` or `style={{ ... }}`, and do not set `element.style.*` from script.
- Use the project's styling system: Tailwind utility classes first, otherwise the project's stylesheet or a scoped `<style>` block. Use theme tokens rather than raw colour values.
- A value known only at run time (a position, a width, a user's chosen colour) may be passed as a CSS custom property, for example `:style="{ '--w': width }"` with `class="w-(--w)"`. Nothing else goes in a style attribute.
- Exception: HTML that goes into email (including text copied into Outlook) must keep inline styles, because mail programs ignore stylesheets. Say so in a comment there.
- When editing a file that already has inline styles, move the ones in the code you touch. Do not rewrite unrelated code.
