# Contributing

Corrections, remarks, and new proofs are welcome as issues or pull requests.

- Open an issue for a mathematical error, a missing attribution, or a typo, with the section or theorem label and the line.
- For a pull request changing `paper/twisted-kahler.tex`, run `cd paper && latexmk -pdf` and state the gate reports you re-ran in the main repository.
- For Lean changes, run `cd lean && lake build Research.TwistedKahler.Basic` and avoid new `sorry`s; record any remaining gap honestly.
- Do not add a cited paper without a located source (title, authors, year, and page/theorem number).
