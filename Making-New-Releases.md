When a new LArSoft version is released, it is customary to create a new release of the dune software stack and install these on `cvmfs`.  This consists of 1) updating dunecore's dependence on LArSoft 2) making new tags of the software stack repositories 3) building the new release on the Jenkins 4) distributing on `cmvfs`.

## Before Starting
One should have a local release with all packages in the dune software suite. This can be done by typing `mrb g dune_suite` in the `srcs` directory. Before starting with the releases, it is best practice to update each repository from its remote git repository. Commit any of your own local changes in the repositories and merge into your local develop branch if needed, then use the following command to `git pull` from each (starting from within your `srcs` area):

`for i in */; do echo $i; cd $i; git pull; cd ../; done`

You'll also want to update the master branch, as this is updated during the release flow. If others have made new releases, you'll need this history in your local repos.

`for i in */; do echo $i; cd $i; git fetch origin master:master; cd ../; done`

## Updating LArSoft Dependence
In your local LArSoft directory, remove your local products directory and make a new local products directory for the latest version using `mrb newDev -p -v <version> -q <quals>`. I recommend just using e20:prof for the quals.

Then, update the `larsoft` version in `dunecore/ups/product_deps`.

Additionally, some other dependencies might need to be updated. `duneutil/scripts/list_dependencies.py` can be used (after sourcing local products) to list the dependencies and their current versions. Look through this list and find the latest/newly required versions of each dependency (using `ups list -aK+ <product>`) and update if needed.

Run test a build, and commit the changes before moving on:

`for i in */; do echo $i; cd $i; git commit -a -m 'Update dependencies.'; cd ../; done`

## Making New Tags
Before building on Jenkins, a tag for each repository is needed, followed updating the versions/dependencies within the suite. The first can be started using the following command from within `srcs`:

`for i in */; do echo $i; cd $i; git flow release start <version>; cd ../; done`

Note that the version should be of the form: `vXX_YY_ZZ_dd` where `XX_YY_ZZ` corresponds to the version of LArSoft depended on within `dunecore`, and `dd` denotes the suite release for that version (starting at `00`).

If you get this error `Fatal: Not a gitflow-enabled repo yet. Please run 'git flow init' first.` Do this:

`for i in */; do echo $i; cd $i; git flow init -d; cd ../; done`

This only needs to be done once. 

### Updating Dependencies Within the Suite
A script is available in `duneutil` that can be used to update the version numbers defined within CMake and ups/product_deps files. This is invoked with the following command:

`./path/to/local/duneutil/fix_deps_cmake.py <version>` where `<version>` matches above.

At this point, that's all the changes that are needed. It is a good idea to build locally again before finishing the tagging. Clear the MRB_BUILDDIR, remove the local products directory and get a new one, then build again and watch out for any issues. 

### Finishing Tags
If the local test build succeeds, it's time to finish the tags. Use the following command from within `srcs` to commit the version number updates:

`for i in */; do echo $i; cd $i; git add -u; git commit -m "Updating version to <version>"; cd ../; done`

Then you can finish the release tags similarly:

`for i in */; do echo $i; cd $i; git flow release finish -m "<version>"; cd ../; done`

Note that `vi` windows will pop up containing automatically generated merge messages. Just `:q` past these. 

Then, you must push the tag, master, and develop branches. Use the following command:

`for i in */; do echo $i; cd $i; git push; git push origin master; git push origin <version>; cd ../; done`

## Building on Jenkins
Now, it's time to build on Jenkins. First, you must build a new release of `duneutil`, distribute that on `cvmfs`, and then a new release of the rest of the suite.

### Building duneutil
Log on to [Jenkins](https://buildmaster.fnal.gov/buildmaster/view/DUNE/) and click on [duneutil-release-build](https://buildmaster.fnal.gov/buildmaster/view/DUNE/job/duneutil-release-build/). Then, select "Build with Parameters" on the sidebar, enter in the newest version of the suite/duneutil and build it. This should take only a minute or so.

### Distributing duneutil
It's time to fetch the duneutil build, and then distribute it on cvmfs. Use the script `copyFromJenkins` as follows on a gpvm (in a `/dune/data/` area) to grab the latest build:

`source ~/copyFromJenkins -q e20 -q c7 duneutil-release-build` 

This will fetch four tarballs from Jenkins that will need to unpacked and synced to `cvmfs`.

Log on to `dunegpvm01` with the `dune` username. You will be in the products staging area that will be synced with `cvmfs` after unpacking the duneutil tarballs. First unpack these using the following command for each of the four tarballs:

`tar -xf /dune/data/users/<username>/path/to/Release/duneutil-<version>-slf7-x86_64-<qual>.tar.bz2` 

Note that the underscores will be replaced by periods in <version> (i.e. it will be `v09.43.00.00`) and the colons will also be replaced by dashes (i.e. `e20-prof`). 

Once all four are unpacked, it is time to sync with `cmvfs`. From dune@dunegpvm.fnal.gov, you must log on to another machine as follows:

`ssh -l cvmfsdune oasiscfs.fnal.gov`

Then sync the duneutil directory:

`dune-sync dune/duneutil`

Soon after this, the new version of `duneutil` will appear on `cvmfs` and the build for the rest of the suite can be performed. 

### Building the Suite
When `duneutil` is available, navigate back to Jenkins and select [dunesw-release-build](https://buildmaster.fnal.gov/buildmaster/view/DUNE/job/dunesw-release-build/) and, within that, "Build with Parameters". Enter in the version and start the build. This should take about 20 minutes.

### Distributing the Suite
When the suite build is finished, fetch it on a gpvm in a similar way to duneutil:

`source ~/copyFromJenkins -q e20 -q c7 duneutil-release-build`

This will fetch 44 tars (4 for each 11 repo). Log back on to dune@dunegpvm01.fnal.gov and unpack all of these similarly to above:

`for i in /path/to/tarballs/*bz2; do tar -xf $i; done`

Log back on to the machine used for syncing and use this handy script to sync all of the directories as such:

`./sync-suite.sh`

The new versions of the suite will soon be available on `cvmfs`.