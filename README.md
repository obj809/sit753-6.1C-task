# sit753-6.1C-task

A mock 7-stage Jenkins pipeline (`Jenkinsfile`). Jenkins polls this repo for new commits
(Poll SCM) and runs the pipeline when one is pushed. Each stage only prints the task it would
perform and a tool that could be used:

1. Build
2. Unit and Integration Tests
3. Code Analysis
4. Security Scan
5. Deploy to Staging
6. Integration Tests on Staging
7. Deploy to Production

Test change #1 to trigger a build.

