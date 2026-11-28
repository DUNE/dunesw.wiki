When a new LArSoft version is released, it is customary to create a new release of the dune software stack and install these on `cvmfs`.  This consists of 1) updating dunecore's dependence on LArSoft 2) making new tags of the software stack repositories 3) building the new release on the Jenkins 4) distributing on `cmvfs`.

## Before Starting

### Testing Pull Requests on Jenkins

Tip on testing the build of the DUNE software stack on Jenkins with a pull request:  Add a comment in the PR conversation

`trigger build with DUNE/[repo]#PRNUMBER`

and you can do multiple PRs with that i.e. 

`trigger build with DUNE/dunesw#73 DUNE/dunereco#58 (numbers are made up)`

### Set up your local test release

One should have a local release with all packages in the dune software suite. This can be done by typing `mrb g dune_suite` in the `srcs` directory. Before starting with the releases, it is best practice to update each repository from its remote git repository. Commit any of your own local changes in the repositories and merge into your local develop branch if needed, then use the following command to `git pull` from each (starting from within your `srcs` area):

```sh
for i in */; do echo $i; cd $i; git pull; cd ../; done
```

You'll also want to update the master branch, as this is updated during the release flow. If others have made new releases, you'll need this history in your local repos.

```sh
for i in */; do echo $i; cd $i; git fetch origin master:master; cd ../; done
```

## Updating LArSoft Dependence
In your local LArSoft directory, remove your local products directory and make a new local products directory for the latest version using 

```sh
mrb newDev -p -v <lversion> -q <quals>
```

Where \<lversion\> is LArSoft version in the format vXX_YY_ZZ.

We recommend just using `e26:prof` for the quals.

Then, update the `larsoft` version in `dunecore/ups/product_deps`.

Additionally, some other dependencies might need to be updated. `duneutil/scripts/list_dependencies.py` can be used (after sourcing local products) to list the dependencies and their current versions. Look through this list and find the latest/newly required versions of each dependency (using `ups list -aK+ <product>`) and update if needed.

Run a local test a build, and commit the changes before moving on:

```sh
for i in */; do echo $i; cd $i; git commit -a -m 'Update dependencies.'; cd ../; done
```
## Push Updated Dependencies
Now that the larsoft version has been updated and major patches/pull requests/commits for this release have been built locally, it is time to push all these changes to the remote repository before testing the rest of the builds using the CI test framework. Go ahead and push these changes (from within the srcs dir)

```sh
for i in */; do echo $i; cd $i; git push; cd ../; done
```

## Running CI Tests
A crucial step in the release process is ensuring that the Continuous Integration (CI) tests succeed. All builds must be verified and tests passed before creating new tags.

Quick Links
* **[DUNE CI Web Monitoring Page](https://dbweb1.fnal.gov:8443/LarCI/app/ns:dune/view_builds/index)**
---
### Step 1: Environment Setup
Connect to **`dunegpvm[01-16].fnal.gov`** as the **`duneci`** account and run the setup script:

```bash
# Setup the CI environment
source /exp/dune/app/users/vito/CI/setup_ci.sh
```

### Step 2: Trigger CI Tests
Starting with LArSoft v11 (dunesw v11_00_00d00), DUNE is built only with `e28`. Run the following loop command to trigger tests for `e28` (in both `prof` and `debug` modes):
```bash
for i in e28; do 
    for j in prof debug; do 
        trigger_token_3 --build-delay 0 \
                        --token -i dune \
                        --role ci \
                        --version develop \
                        --force-platform slf7 \
                        --quals "${i}:${j}" \
                        --jobname dune_ci \
                        --workflow duneswstandalone_wf

    done; 
done
```

For releases based on LArSoft versions before v11, use `e26` and `c14` instead:
```bash
for i in e26 c14; do 
    for j in prof debug; do 
        trigger_token_3 --build-delay 0 \
                        --token -i dune \
                        --role ci \
                        --version develop \
                        --force-platform slf7 \
                        --quals "${i}:${j}" \
                        --jobname dune_ci \
                        --workflow duneswstandalone_wf

    done; 
done
```

### Step 3: Result Analysis & Troubleshooting
Monitor the results on the dashboard and follow these guidelines:
| Status | Condition | Action Required |
| :--- | :--- | :--- |
| **Success (Green)** | All tests pass | **No action needed.** Proceed with the release. |
| **Build Fail (Red X)** | Compilation/Build failure | Click the **'X'**, check the log, and contact relevant developers. |
| **Warning (Yellow)** | CPU/Memory slightly over limits | **Safe to ignore** if the values are close to limits. |
| **Suspicious** | Abnormally low CPU usage | **Investigate.** This is evidence of a logic or process failure. |

> [!IMPORTANT]
> **Priority Check:** The **`e26:prof`** version is the most critical. If all `e26:prof` tests pass, you may proceed even if other versions show minor warnings.


## Making New Tags
Before building on Jenkins, a tag for each repository is needed, followed updating the versions/dependencies within the suite. The first can be started using the following command from within `srcs`:

```sh
for i in */; do echo $i; cd $i; git flow release start <dversion>; cd ../; done
```

Note that the \<dversion\> should be of the form: `vXX_YY_ZZdDD` where `XX_YY_ZZ` corresponds to the version of LArSoft depended on within `dunecore`, and `DD` denotes the suite release for that version (starting at `00`).

If you get this error `Fatal: Not a gitflow-enabled repo yet. Please run 'git flow init' first.` Do this:

```sh
for i in */; do echo $i; cd $i; git flow init -d; cd ../; done
```

This only needs to be done once. 

### Updating Dependencies Within the Suite
A script is available in `duneutil` that can be used to update the version numbers defined within CMake and ups/product_deps files. This is invoked with the following command:

```sh
./duneutil/scripts/fix_deps_cmake.py <dversion>
```
where `<dversion>` matches above.

At this point, that's all the changes that are needed. It is a good idea to build locally again before finishing the tagging. Clear the MRB_BUILDDIR, remove the local products directory and get a new one, (these two operations can be done with the command `mrb zd`) then build again and watch out for any issues. 

### Finishing Tags
If the local test build succeeds, it's time to finish the tags. Use the following command from within `srcs` to commit the version number updates:

```sh
for i in */; do echo $i; cd $i; git add -u; git commit -m "Updating version to <dversion>"; cd ../; done
```

Then you can finish the release tags similarly:

```sh
for i in */; do echo $i; cd $i; git flow release finish -m "<dversion>"; cd ../; done
```

Note that `vi` windows will pop up containing automatically generated merge messages. Just `:q` past these. 

Then, you must push the tag, master, and develop branches. Use the following command:

```sh
for i in */; do echo $i; cd $i; git push; git push origin master; git push origin <dversion>; cd ../; done
```

## Building on Jenkins
Now, it's time to build on Jenkins. First, you must build the new release of the suite and then distribute that on `cvmfs`.

### Building the Suite
Log on to [Jenkins](https://buildmaster.fnal.gov/buildmaster/view/DUNE/) and select [dunesw-release-build](https://buildmaster.fnal.gov/buildmaster/view/DUNE/job/dunesw-release-build/) and, within that, "Build with Parameters". Enter in the version and start the build. This should take about 20 minutes.

### Distributing the Suite
When the suite build is finished, fetch it on a gpvm using this [script](https://scisoft.fnal.gov/scisoft/bundles/tools/copyFromJenkins) (copy contents into your a script in your home area).

**Starting with LArSoft v11 (dunesw v11_00_00d00)**, the suite is built only with `e28`:
```sh
source /path/to/duneutil/scripts/copyFromJenkins -q e28 dunesw-release-build
```
This will fetch 26 tarballs (2 for each of 13 repositories: `e28` `prof` and `debug`) and two text files containing manifests.

**For releases based on LArSoft versions before v11**, use `e26` and `c14` instead:
```sh
source /path/to/duneutil/scripts/copyFromJenkins -q e26 -q c14 dunesw-release-build
```
This will fetch 52 tarballs (4 for each of 13 repositories) and four text files containing manifests. 

(this needs a lightly modified copyFromJenkins script to understand ALMA9.3 -- we used to need -m ALMA9 but no longer as of Nov 2025)

Log back on to dune@dunegpvm01.fnal.gov and unpack all of these similarly to above:

```sh
for i in /path/to/tarballs/*bz2; do tar -xf $i; done
```

Once all are unpacked, it is time to sync with `cvmfs`. You must then log on to another machine as follows:

```sh
ssh -l cvmfsdune oasiscfs.fnal.gov
```

As of June 25, 2024, the node oasiscfs.fnal.gov is running under Alma Linux 9.

Use this handy script to sync all of the directories as such:

```sh
./sync-suite.sh
```

The new versions of the suite will soon be available on `cvmfs` (around half an hour should be good enough).

Also upload the tarfiles and manifests to the SciSoft web server.  In the directory containing the 48 tars and nothing else:

```sh
copyToSciSoft *.bz2
```

and

```sh
copyToSciSoft *.txt
```

If you have other things in that directory, use more specific wildcards, such as those containing the version tag.