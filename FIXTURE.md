# Van der Waerden smoke fixture

This repository is a maintainer smoke fixture of the [Big O Speedrun verifier](https://github.com/bigospeedrun/verifier)
(issue 259). It holds an unchanged copy of the package of Max Petersen (@mvp593) at
[mvp593/math@3ae1e6e13268cb9e8f08824308b1ee9c273f1303](https://github.com/mvp593/math/tree/3ae1e6e13268cb9e8f08824308b1ee9c273f1303),
the `van-der-waerden` branch, with Max's own LICENSE (Apache-2.0) and NOTICE. This file is the only addition. No Lean file,
license, notice or Lake file is changed.

The smoke runs the closed `van-der-waerden` route on the package at the coefficient `47/400`. A mutation asks for the next
larger coefficient on the same proof and must be refused. Both runs are test runs and post nothing.
