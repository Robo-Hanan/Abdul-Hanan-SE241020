# SE241020-AbdulHanan — DevOps Assignment 1

CI/CD with GitHub Actions. The workflow in `.github/workflows/main.yml` runs
automatically on every push to `main`: it checks out the code, sets up Node.js,
starts `app.js` and checks its response.

## Test branch
This line was pushed to the `test` branch. The workflow only runs on `main`, so no run starts.
