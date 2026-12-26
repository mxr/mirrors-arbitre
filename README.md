# arbitre mirror

Mirror of arbitre for pre-commit. Created with
[pre-commit-mirror-maker](https://github.com/pre-commit/pre-commit-mirror-maker).

For pre-commit: see https://github.com/pre-commit/pre-commit

For arbitre: see https://github.com/jdx/arbitre

### Using arbitre with pre-commit

Add this to your `.pre-commit-config.yaml`:

```yaml
-   repo: https://github.com/mxr/mirrors-arbitre
    rev: ''  # Use the sha / tag you want to point at
    hooks:
    -   id: arbitre
```

arbitre checks the scripts in `run:` steps only if it finds shellcheck and pyflakes. To install them with the hook, add
them to `additional_dependencies`:

```yaml
-   repo: https://github.com/mxr/mirrors-arbitre
    rev: ''  # Use the sha / tag you want to point at
    hooks:
    -   id: arbitre
        additional_dependencies: [shellcheck-py, pyflakes]
```

To choose a [profile](https://arbitre.jdx.dev/config#profiles) or apply safe fixes, set `args`, such as
`args: [--profile=correctness, --fix]`.
