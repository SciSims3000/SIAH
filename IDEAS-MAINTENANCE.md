# Ideas library maintenance

- Shared register: `data/pedagogy.json`. Each idea has a single ID and may belong to several collections.
- For every new entry, set `added` to the actual date of addition (ISO YYYY-MM-DD), keeping `sourceDate` independent.
- For each release, increment `data/ideas-release.json` version by one minor integer (e.g. 1.13 to 1.14); update the release date and notes. Keep individual paper versions unchanged unless their text changes.
- Update the fallback release version and script cache parameter in the five library HTML pages when releasing code changes.
- The latest-five panel uses recorded addition dates, falling back to source dates for the imported archive. It excludes non-paper concepts and supporting materials.
- All HTML pages use the shared root `favicon.svg`.
