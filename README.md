# GitHub Actions Practice

## Concepts

### 1. Workflows

A workflow is an automated process that GitHub Actions runs when a specific event occurs in a repository.

To create a GitHub Actions workflow, you need to create a directory named `.github/workflows` in the root of your repository.

- Each workflow is defined in a YAML file.
- A repository can contain multiple workflow files.
- Each workflow can contain one or more jobs.
- Workflows can run automatically or manually.

**Example directory structure:**

```text
my-project/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── deploy.yml
├── src/
└── README.md
```
