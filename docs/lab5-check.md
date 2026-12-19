# Required CI check

The `test` job runs Ruff and pytest on every pull request.
When it fails, open the failed step, fix the problem on the same
branch and push a new commit. Wait for the required check to pass.
