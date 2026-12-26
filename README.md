# cg-benches-ui

One stylesheet for all the benches: racks, knobs, flips, faders, cards.

- `cg.css` is the library. Gadgets load it with `<link rel="stylesheet" href="https://cgponkotsu.github.io/cg-benches-ui/cg.css">` above their own `<style>`.
- `index.html` is the editor: type in cg.css, see every gadget wear it, then commit. Add a gadget to the preview on the `G=` line.
- `parts.html` is one of everything, with working knobs. Copy it to start a new gadget.

Need a tweak mid-gadget? Put it in that gadget's own `<style>`; it wins over cg.css. If it turns out good, move it here.
