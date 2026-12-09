# Design Systems

A collection of DESIGN.md files. Each file is a complete design system spec: palette, typography, spacing, components, and usage notes, written so an agent or a designer can build from it directly.

## Catalog

| Design | Description | Folder |
| --- | --- | --- |
| Your Customer | A timeless, UX-first, flat-first design system with a strict color palette, disciplined typography, and developer-ready specifications for durable web applications. | [DESIGN/your-customer](DESIGN/your-customer) |
| Luciradae | Liquid Glassmorphism built on a Granite tonal palette, paired with Charcoal-toned photography, atmospheric gradients, and disciplined directional lighting. | [DESIGN/luciradae](DESIGN/luciradae) |

## Structure

Each design lives in its own folder under `DESIGN/`, named in lowercase with hyphens. One design per folder, one `DESIGN.md` per design.

```
DESIGN/
  <name>/
    DESIGN.md
```

## Adding a design

1. Create `DESIGN/<name>/DESIGN.md`.
2. Write the full spec in that file: palette, typography, spacing, components, and states.
3. Keep it self-contained. A design must not depend on files from another design.
4. Add a row for the design to the Catalog table above, and add a `README.md` in the design folder.

## License

MIT. See [LICENSE](LICENSE).
