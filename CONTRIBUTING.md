# Contributing

Thanks for looking at Kopolart. The family is small and the process is deliberately simple.

## Report a bug

Open an issue with:

- the font file and style (e.g. `Kopolart-RegularItalic.ttf`)
- the application and version
- the text, size, and a screenshot if possible
- the expected shape and what you see instead

Glyph-specific reports are most useful with a crop at 400–800 px and a second crop at the size where the problem appears.

## Propose a change

- **Outline corrections** — describe the glyph, the contour, and the intended shape. Point-level patches are welcome if they preserve the contour count.
- **New glyphs** — check that the codepoint is not already mapped and that the shape matches the family's contrast and terminals. Include a proof at 16, 72, and 400 px.
- **Kerning** — give the pair, the current value, the proposed value, and a sample word.
- **Documentation / specimen** — small PRs are fine; keep the page dependency-free.

## Pull requests

1. Fork the repository.
2. Make the change on a branch.
3. Rebuild the affected styles and include before/after proofs in the PR.
4. Run the QA checks in [BUILD.md](BUILD.md).
5. Describe the change and the license implication (all contributions are accepted under OFL 1.1).

Please do not rename the family or add Reserved Font Names. Kopolart is intentionally unrestricted; the upstream “Averia” names remain reserved by their copyright holder.

## License

By contributing you agree that your contribution is licensed under the SIL Open Font License 1.1.
