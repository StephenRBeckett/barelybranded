# BAA-202-BarelyBranded

Single-file static web app (`index.html`, vanilla JS, one IIFE). No build, no dependencies.

- State object `S`, saved to localStorage key `brand-guide-builder-v1`.
- Steps: About you, Voice, Colour, Type, Logo, Documents, Rules, Export (`STEPS` / `STEP_VIEW`).
- Outputs: `docHTML()` (guide), `exportHTML()` (downloadable guide), `brief()` (plain-text brief for Claude).
- Test hook: `window.__bgb`.
- Keep it neutral and public: the Barely Artificial guide was only an example, not the house style.
- Users are non-technical. Keep wording plain and downloads simple.
