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

## Setting Up a Development Area
In order to develop/edit any of the software stack, a LArSoft development area is required. This area will be located in a subdirectory within a larger `workspace` directory (i.e. /dune/app/users/<username> on a dunegpvm). Create a new directory in your workspace with a name of your choosing (i.e. `larsoft`) and enter it

```
mkdir larsoft
cd larsoft
```

Now it is time to configure this directory as a development area:

```mrb newDev -v <version> -q <qual>``` 

where `<version>` and `<qual>` are your choice. Normally, `<version>` will correspond to the LArSoft version found within [dunecore's current product dependency file](https://github.com/DUNE/dunecore/blob/develop/ups/product_deps#L37). Note that if you intend to work on a different commit of one of the repositories, the LArSoft version will change accordingly. 

## Upgrading your LArSoft Version