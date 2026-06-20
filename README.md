# kicad-symbols (jsDelivr mirror for kisch)

A faithful mirror of the official **KiCad symbol libraries** release tags, hosted on GitHub so
that **jsDelivr** can serve the `.kicad_sym` files **with CORS** to browsers.

- **Upstream (canonical):** https://gitlab.com/kicad/libraries/kicad-symbols (GitLab does not
  send permissive CORS headers, so it cannot be fetched directly from a web app).
- **Why a mirror:** jsDelivr serves GitHub (and npm) with `access-control-allow-origin: *` and
  immutable `@<tag>` URLs. The official GitHub copy (`KiCad/kicad-symbols`) was frozen at v5.1.7
  when KiCad moved library hosting to GitLab, so it lacks modern releases.
- **What is mirrored:** release tags for KiCad 8 / 9 / 10 (the formats the `kisch` resolver
  understands: flat `<Lib>.kicad_sym` on 8/9, directory `<Lib>.kicad_symdir/<Symbol>.kicad_sym`
  on 10+). Synced weekly by `.github/workflows/mirror.yml` (and on demand).

## How `kisch` uses it
```
registry github.com/<owner>/kicad-symbols       # this repo
ic U1 Amplifier_Operational:LM358               # → cdn.jsdelivr.net/gh/<owner>/kicad-symbols@<tag>/...
```
`@<tag>` pins a version; without a pin the resolver picks the latest release tag.

## License / attribution
The KiCad libraries are licensed under **CC-BY-SA 4.0** with the KiCad library exception
(using symbols in your designs imposes no obligations; **redistributing the library collection**
— as this mirror does — must stay under CC-BY-SA 4.0 and retain attribution + the license
documents). This mirror preserves `LICENSE.md` and the full upstream history, satisfying those
terms. All credit for the library content belongs to the **KiCad Libraries Team** and
contributors. This repository adds no symbols of its own; it only re-hosts upstream tags.
