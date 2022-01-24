# dunesw Wiki

[Legacy Redmine wiki for dunetpc](https://cdcvs.fnal.gov/redmine/projects/dunetpc/wiki/Wiki)   (login required)

[[Building the dunesw software stack|duneswbuildentirestack]]

## Introduction
dunesw is the overarching package of the DUNE software suite. It ultimately depends on [LArSoft](https://github.com/LArSoft/) (through its dependencies on the rest of the software suite). This is an event-processing package which itself is based on [art](https://github.com/art-framework-suite). LArSoft usually has a weekly release, and the DUNE software suite will have a new release built on each weekly release.

dunesw is the top of the DUNE software stack as shown below. The rest of the software suite includes duneexamples, dunedataprep, protoduneana, duneprototypes, duneana, dunesim, dunecalib, duneopdet, dunereco, dunecore, and duneutil. Their relations/dependencies are shown within the figure below.
![](https://github.com/calcuttj/split_dunetpc/blob/main/first_try/ups_depgraph/dg-000001.png)


## Quick Start
A version of dunesw can be quickly set up using `ups` commands. This is useful if you do not need to make any developments to code within any of the sub-repositories. To list the available versions of dunesw, use:

```ups list -aK+ dunesw```

To set up a version of dunesw use

```setup dunesw <version> -q <quals>```
