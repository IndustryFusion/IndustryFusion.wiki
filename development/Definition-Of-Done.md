# Definition of Done (DoD)

1. Implementation is done.
1. Database migration scripts are up-to-date.
    1. `demoinserts.sql`, which is located in the [machine-configs repo](https://github.com/mattmikulina/IndustryFusion-machine-configs/blob/master/_SQL-Demoinserts/demoinserts.sql) is up-to-date. Use the following example for the git commit message. The commit hash is meant to be within the [IndustryFusion repo](https://github.com/IndustryFusion/IndustryFusion):
     ```
        - Flyway version: 3
        - Merge commit hash IndustryFusion repo: b84bc890bd9f7266e17def4b517e79086d69e410 
     
     ```
    
1. Intellj is free of code problems: 
    1. Checkstyle 
    1. Typescript linter
    1. PMD 
    1. TBD: ...
1. Automated tests are error-free.
1. Manual tests are done. 
1. Technical review is done based on a merge/pull request.
    1. TBD: Enforce merge/pull requests for development branch 
    1. No TODOs
    1. No console.log
1. Code is comitted and merged in the correct branch.  
1. The old branch is deleted local and remote. 
1. CI pipeline is "green".