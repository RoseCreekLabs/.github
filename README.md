# Rose Creek Labs `.github`

This special repository holds the public organization profile and default community health files for **[Rose Creek Labs](https://github.com/RoseCreekLabs)** (`rosecreeklabs.com`), an applied AI and data science consulting LLC based in San Diego, CA.

GitHub automatically surfaces files in this repository across the organization: `profile/README.md` renders on the main org overview page, and root-level policy files act as defaults for any public `RoseCreekLabs` repository that does not define its own local override.

## Repository Layout

| Path | Purpose |
| :--- | :--- |
| [`profile/README.md`](./profile/README.md) | Public README displayed on [github.com/RoseCreekLabs](https://github.com/RoseCreekLabs) |
| [`profile/assets/rcl-banner-light.svg`](./profile/assets/rcl-banner-light.svg) | Typographic header banner for light-mode GitHub viewers |
| [`profile/assets/rcl-banner-dark.svg`](./profile/assets/rcl-banner-dark.svg) | Typographic header banner for dark-mode GitHub viewers |
| [`SECURITY.md`](./SECURITY.md) | Default vulnerability reporting instructions, response targets, and safe harbor |
| [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) | Default Contributor Covenant v2.1 community standards and enforcement guidelines |

## Brand Tokens (Banner Assets)

Both SVG banners use the Rose Creek Labs palette and contain no duplicated avatar emblem so they pair cleanly with the organization profile icon:

| Token | Hex | Usage |
| :--- | :--- | :--- |
| Deep Coastal Navy | `#122B43` | Dark banner background, light banner headline, top accent bar |
| Copper / Burnished Gold | `#C88246` | Primary signal curve, hairline rule, eyebrow accent, active node |
| Coastal Slate | `#4A5B6B` | Secondary copy, contours, subtle dot-grid backdrop |
| Warm Off-White | `#F7F6F3` | Light banner canvas, dark banner primary headline |

The `<picture>` block in [`profile/README.md`](./profile/README.md) automatically switches between the dark and light SVG variants via `prefers-color-scheme`.

## Editing Notes

- Keep the default branch named `main` so links inside `profile/README.md` pointing to `blob/main/SECURITY.md` and `blob/main/CODE_OF_CONDUCT.md` resolve cleanly.
- To override a policy for a specific repository, add a repository-local `SECURITY.md` or `CODE_OF_CONDUCT.md` inside that repo's root or `.github/` folder.
- **Contact:** [rosecreeklabs@gmail.com](mailto:rosecreeklabs@gmail.com) · [rosecreeklabs.com](https://rosecreeklabs.com)
