When a new LArSoft version is released, it is customary to create a new release of the dune software stack and install these on `cvmfs`.  This consists of 1) updating dunecore's dependence on LArSoft 2) making new tags of the software stack repositories 3) building the new release on the Jenkins 4) distributing on `cmvfs`.

## Before Starting
Before starting with the releases. It is best practice to update each repository from its remote git repository. Commit any of your own local changes in the repositories, then use the following command to `git pull` from each (starting from within your `srcs` area):

`for i in */; do echo $i; cd $i; git pull; cd ../; done`

## Updating LArSoft Dependence
In your local LArSoft directory, remove your local products directory and make a new local products directory for the latest version using `mrb newDev -p -v <version> -q <quals>`. I recommend just using e20:prof for the quals.

Then, update the `larsoft` version in `dunecore/ups/product_deps`.

Additionally, some other dependencies might need to be updated. `duneutil/scripts/list_dependencies.py` can be used (after sourcing local products) to list the dependencies and their current versions. Look through this list and find the latest/newly required versions of each dependency (using `ups list -aK+ <product>`) and update if needed.

Run test a build, and commit the changes before moving on.

## Making New Tags
Before building on Jenkins, a tag for each repository is needed, followed updating the versions/dependencies within the suite. The first can be started using the following command from within `srcs`:

`for i in */; do echo $i; cd $i; git flow start release <version>; cd ../; done`

Note that the version should be of the form: `vXX_YY_ZZ_dd` where `XX_YY_ZZ` corresponds to the version of LArSoft depended on within `dunecore`, and `dd` denotes the suite release for that version (starting at `00`).

### Updating Dependencies Within the Suite
A script is available in `duneutil` that can be used to update the version numbers defined within CMake and ups/product_deps files. This is invoked with the following command:

`./path/to/local/duneutil/fix_deps_cmake.py <version>` where `<version>` matches above.

At this point, that's all the changes that are needed. It is a good idea to build locally again before finishing the tagging. Clear the MRB_BUILDDIR, remove the local products directory and get a new one, then build again and watch out for any issues. 

### Finishing Tags
If the local test build succeeds, it's time to finish the tags. Use the following command from within `srcs` to commit the version number updates:

`for i in */; do echo $i; cd $i; git add -u; git commit -m "Updating version to <version>"; cd ../`

Then you can finish the release tags similarly:

`for i in */; do echo $i; cd $i; git flow release finish -m "<version>" cd ../`

Note that `vi` windows will pop up containing automatically generated merge messages. Just `:q` past these. 

Then, you must push the tag, master, and develop branches. Use the following command:

`for i in */; do echo $i; cd $i; git push; git push origin master; git push origin <version>; cd ../; done`
