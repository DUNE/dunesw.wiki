# How to trigger a CI test and update reference files

## LAr_CI Information

[CI Link in Redmine](https://cdcvs.fnal.gov/redmine/projects/lar_ci/wiki)  which includes a link to the monitoring web page.

## Update reference files:

* setup dunesw
* setup lar_ci
* kx509
* voms-proxy-init -noregen -rfc -voms dune:/dune/Role=Analysis
* trigger --build-delay 0 --workflow Update_ref_files_DUNESW_wf --version develop

Other useful commands:  voms-proxy-info --all

## How to update memory and CPU range limits

Edit dunesw/dunesw/test/ci/ci_tests.cfg
