# Proposals

This directory contains proposals for changes to DuraShare. The preamble and status values follow [BIP 3](https://github.com/bitcoin/bips/blob/master/bip-0003.md). The sections follow [PEP 12](https://peps.python.org/pep-0012/), which is designed for proposals that change an existing specification.

## Purpose
- **Proposals** are the decision record: motivation, rationale, rejected ideas, compatibility, and outcome.
- **Specs** are the normative text: `manual_spec/` and `software_spec/`.
- The Specification and Rationale sections are written so they can be carried into the DuraShare BIP without rewriting.
- Implementation-only changes belong in the implementation repositories, not here.

## Preamble
- **Type**: `Specification` changes normative behavior; `Informational` and `Process` do not.
- **Target**: the spec the proposal changes: `manual_spec`, `software_spec`, `both`, or `none`. This field replaces BIP 3's Layer, which does not apply to DuraShare.
- **Discussion**: one dated line per venue where the proposal was discussed, such as a GitHub issue.
- **Version**: `MAJOR.MINOR.PATCH`. Drafts use `0.x.y`; `1.0.0` marks Complete.

## Status
- **Draft**: open for discussion; may change.
- **Complete**: specification text, rationale and test vectors are final; ready to merge into the spec.
- **Deployed**: merged into a released spec version.
- **Closed**: rejected, withdrawn or replaced. The reason goes in the Changelog.

## Files
- `0000-template.md`: proposal template
- `NNNN-short-title.md`: proposals, numbered in order
- `NNNN/`: supporting files for a proposal, when needed
