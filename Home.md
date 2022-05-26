# <u>N</u>OELLE <u>O</u>ffers <u>E</u>mpowering <u>LL</u>VM <u>E</u>xtensions

## Disclaimer
This wiki is a living document that is still under construction. If you find any issues with this wiki please open a new issue with the `wiki` label. If you would like to join the documentation initiative for NOELLE, contact [Tommy McMichen](https://github.com/tommymcm).

## Table of Contents
- [Description](#description)
- [Version](#version)


## Description
NOELLE provides abstractions to help build advanced code analyses and transformations.

NOELLE is in active development so more tools, tests, and abstractions will be added.

We release NOELLE's source code in the hope of benefiting others. 
You are kindly asked to acknowledge usage of the tool by citing the following paper:
```
@inproceedings{NOELLE,
    title={{NOELLE} {O}ffers {E}mpowering {LL}VM {E}xtensions},
    author={Angelo Matni and Enrico Armenio Deiana and Yian Su and Lukas Gross and Souradip Ghosh and Sotiris Apostolakis and Ziyang Xu and Zujun Tan and Ishita Chaturvedi and David I. August and Simone Campanoni},
    booktitle={International Symposium on Code Generation and Optimization, 2022. CGO 2022.},
    year={2022}
}
```

In addition to this wiki, you can find:
- a [video](https://www.youtube.com/watch?v=whORNUUWIjI&t=7s) introducing NOELLE
- the [paper](http://www.cs.northwestern.edu/~simonec/files/Research/papers/HELIX_CGO_2022.pdf)
- the slides we use in the class [Advanced Topics in Compilers](http://www.cs.northwestern.edu/~simonec/ATC.html)
  (Projects that students do in this class are built upon NOELLE)

Most of the internal code is documented by the comments within the code. You can fall back to them whenever the wiki does not provide the information.

Can't find something? Open an issue with the `wiki` label.


## Version
The latest stable version is 9.6.0 (tag = `v9.6.0`).

### Version Numbering Scheme
The version number is in the form of \[v _Major.Minor.Revision_ \]
- **Major**: Each major version matches a specific LLVM version (e.g., version 9 matches LLVM 9, version 11 matches LLVM 11)
- **Minor**: Starts from 0, each minor version represents either one or more API replacements/removals that might impact the users OR a forced update every six months (the minimum minor update frequency)
- **Revision**: Starts from 0; each revision version may include bug fixes or incremental improvements

#### Update Frequency
- **Major**: Matches the LLVM releases on a best-effort basis
- **Minor**: At least once per six months, at most once per month (1/month ~ 2/year)
- **Revision**: At least once per month, at most twice per week (2/week ~ 1/month)
