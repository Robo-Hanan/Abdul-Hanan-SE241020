# Abdul-Hanan-SE241020 — DevOps Lecture 8

CI/CD pipeline with GitHub Actions: on every push / pull request to `main`, the workflow
checks out the code, runs checks, logs in to Docker Hub and builds + pushes
`abdulhananrao/myapp:latest`.

## Pipeline triggers
- `push` to `main` → builds and pushes the image
- `pull_request` to `main` → runs the same pipeline on the PR
