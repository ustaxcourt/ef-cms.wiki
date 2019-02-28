* Write up standardized release notes
* All dependencies are pinned
* No dependencies are deprecated
* Ensure that major events are logged, to allow a security audit
* Web vulnerability scan of the frontend with e.g. OWASP ZAP
* Dependency analysis (e.g., Code Climate or Snyk)
* Code security analysis (e.g., Code Climate or Bandit)
* All volatile data storage is on redundant infrastructure
* Periodic snapshots of all volatile data storage are configured
* More than one person is capable of pushing to prod
* There is monitoring, that alerts a specific human, for both downtime and error/performance problems
* All major changes have been discussed with a third-party security reviewer
* There is a README badge for dependency analysis
* There is a README badge for static code analysis
* There is a dynamic vulnerability report, with documentation for exceptions
* A "beta" label (or equivalent) is prominently featured on the site
* There is a vulnerability disclosure policy advertised publicly