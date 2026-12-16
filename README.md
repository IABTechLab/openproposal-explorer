# OpenProposal documentation site

The documentation site for the [OpenProposal](https://github.com/IABTechLab/OpenProposal) specification, version 1.0. It covers the object model, every field and who can change it, the channel profiles, the lifecycle of a deal, examples for each channel and what changed in 1.0.

The site is built from the specification. Where the two differ, the specification wins.

## Viewing

Served with GitHub Pages from the root of `main`. To view locally, open `index.html` in a browser; there is no build step.

## Object model detail

The detail drawer on the Object model page reads `spec-detail.js`, which is generated from the specification. Regenerate it when the specification changes:

```
python3 tools/build-spec-detail.py path/to/openproposal-3.0.md > spec-detail.js
```

## Contributing

Comments and changes to the specification go to [IABTechLab/OpenProposal](https://github.com/IABTechLab/OpenProposal). Fixes to the site itself can come here as a pull request.
