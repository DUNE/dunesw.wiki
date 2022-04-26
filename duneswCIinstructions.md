# How to trigger a CI test and update reference files

## LAr_CI Information

[CI Link in Redmine](https://cdcvs.fnal.gov/redmine/projects/lar_ci/wiki)  which includes a link to the monitoring web page.

## Update reference files:

* setup dunesw
* setup_fnal_security
* setup lar_ci
* trigger --build-delay 0 --cert /tmp/x509up_u<your_uid> --workflow Update_ref_files_DUNESW_wf --version develop

## How to update memory and CPU range limits

Edit dunesw/dunesw/test/ci/ci_tests.cfg
