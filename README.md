# Kiro Code Review Hook

A reusable Kiro hook and workflow for automated code review of git branches.

## Features

- 🔍 Automated code review triggered by user command
- 📊 Comprehensive analysis of C#, SQL, Proto, and project files
- 📝 Structured review report with severity levels
- ⚙️ Configurable target branch (default: `develop`)

## Installation

### 1. Copy files to your project

Copy the contents of this folder to your project's `.kiro` directory:

```
your-project/
└── .kiro/
    ├── hooks/
    │   └── review-current-branch.kiro.hook
    └── workflows/
        └── review-current-branch.yml
```

### 2. Customize the workflow (optional)

Edit `.kiro/workflows/review-current-branch.yml` to match your project's:

- Coding standards and conventions
- File patterns to review (`.cs`, `.sql`, `.proto`, etc.)
- Architecture rules
- Naming conventions

## Usage

### In Kiro Chat

Type `/review-current-branch` in the Kiro chat to trigger a code review of your current branch against the default target branch (`develop`).

### With custom target branch

```
/review-current-branch target_branch=main
```

### How it works

1. The hook checks if you're on the target branch (if so, nothing to review)
2. Fetches the target branch and generates diffs
3. Analyzes changes by file type (C#, SQL, Proto, csproj)
4. Generates a structured review report

## Configuration

### Hook Configuration (`.kiro/hooks/review-current-branch.kiro.hook`)

```json
{
  "enabled": true,
  "name": "Review Current Branch",
  "description": "Review current branch against target. Use /review-current-branch in chat",
  "version": "1",
  "when": {
    "type": "userTriggered"
  },
  "then": {
    "type": "askAgent",
    "prompt": "First check the current branch with `git branch --show-current`. If the current branch is 'develop', respond with 'Nothing to review - already on develop branch' and stop. Otherwise, execute the review workflow defined in .kiro/workflows/review-current-branch.yml with target_branch=develop"
  }
}
```

### Workflow Configuration (`.kiro/workflows/review-current-branch.yml`)

Key sections to customize:

| Section | Description |
|---------|-------------|
| `inputs.target_branch.default` | Default branch to compare against |
| `steps[0].run` | File patterns to extract diffs for |
| `steps[1].prompt` | Review criteria and checklist |
| `steps[2].template` | Report output format |

## Review Categories

The default workflow checks for:

### C# Code
- Architecture & structure (layered architecture)
- Naming conventions
- Async/await patterns & CancellationToken usage
- Error handling & validation
- Repository & UnitOfWork patterns
- Service registration
- Logging practices
- Security concerns

### SQL Migrations
- File structure & naming
- Idempotent patterns
- Schema usage
- Breaking changes

### Proto Files
- Namespace conventions
- Field number management
- Backward compatibility

### Project Files (.csproj)
- Central package versioning
- Target framework

### Tests
- Test libraries (mocking, assertions)
- Test structure (AAA pattern)
- Test coverage

## Report Output

The review generates a report with:

- **Severity levels**: 🔴 Critical | 🟠 Warning | 🔵 Suggestion
- **Categories**: Architecture | Naming | Security | Performance | Testing | Database | Style
- **Summary**: Issue counts and overall verdict

## Customization Examples

### Change default target branch to `main`

In `review-current-branch.yml`:
```yaml
inputs:
  target_branch:
    description: Target branch to compare against
    default: main
```

And in `review-current-branch.kiro.hook`:
```json
"prompt": "... with target_branch=main"
```

### Add TypeScript review

In the workflow's `run` step:
```yaml
git diff origin/${{ inputs.target_branch }}...HEAD --name-only -- '*.ts' '*.tsx' > changed_ts_files.txt
git diff origin/${{ inputs.target_branch }}...HEAD -- '*.ts' '*.tsx' > ts_diff.patch
```

Then add TypeScript-specific review criteria to the prompt.

### Add Python review

```yaml
git diff origin/${{ inputs.target_branch }}...HEAD --name-only -- '*.py' > changed_py_files.txt
git diff origin/${{ inputs.target_branch }}...HEAD -- '*.py' > py_diff.patch
```

## Requirements

- Kiro IDE with hooks and workflows support
- Git repository with remote configured
- Target branch must exist on remote

## License

MIT
