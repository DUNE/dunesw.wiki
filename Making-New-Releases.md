When a new LArSoft version is released, it is customary to create a new release of the dune software stack and install these on `cvmfs`.  This consists of 1) updating dunecore's dependence on LArSoft 2) making new tags of the software stack repositories 3) building the new release on the Jenkins 4) distributing on `cmvfs`.


# Updating LArSoft Dependence
In your local LArSoft directory, remove your local products directory and make a new local products directory for the latest version using `mrb newDev -p -v <version> -q <quals>`. I recommend just using e20:prof for the quals.

Then, update the `larsoft` version in `dunecore/ups/product_deps`. 

Additionally, some other dependencies might need to be updated. `duneutil/scripts/list_dependencies.py` can be used (after sourcing local products) to list the dependencies and their current versions. Look through this list and find the latest/newly required versions of each dependency (using `ups list -aK+ <product>`) and update if needed.

# 

