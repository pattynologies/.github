# Organization profile

Public gitlink `pattynologies/.github`, checked out inside the docs gitlink at `docs/org-profile`. GitHub shows `profile/README.md` on the organization. The docs repository pins this SHA. The umbrella pins docs. It does not pin this path.

## Language

**Public map**:
`profile/README.md`. It names the private `docs/` folders and the decision titles. It does not copy the pages.
_Avoid_: pasting a how-to, a research note, or a security note onto this page

**Decision index**:
The list between the `adr-index` markers. `node scripts/render-org-profile/render-org-profile.mjs` rewrites that list from `docs/adr`. Do not hand-edit between the markers.
_Avoid_: a second decision list in an application

## Boundaries

- Owns `profile/README.md`.
- Folder lines on that page are hand-edited when a top-level `docs/` folder appears or disappears.
- After this repository changes: conventional-commit and push `pattynologies/.github`, pin that SHA in the docs gitlink, then pin docs from the umbrella.
