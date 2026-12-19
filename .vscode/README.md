# VS Code setup

- **Extensions:** opening the repo prompts for the recommended ones
  (`extensions.json`): clangd for C++ (IntelliSense, navigation, inline
  clang-tidy), `ruff` and `mypy-type-checker` for Python, and the Bazel
  extension.
- **Settings:** `settings.json` turns on format-on-save for C++, Python, and
  Bazel files, and points clangd at the compilation database (`../.clangd`).
  Markdown is formatted after each save by `mdformat` through the
  `emeraldwalk.RunOnSave` extension, which needs `mdformat` on `PATH`
  (`pip install --group docs`).
- **Tasks:** `Cmd+Shift+P → Run Task` has shortcuts for build, test,
  regenerating `compile_commands.json`, and running pre-commit (`tasks.json`).
  "Test current package" runs the tests next to the open file; the filtered
  variant prompts for a googletest filter such as `GaussianPdf.*`.
- **CodeLens:** each target in a `BUILD.bazel` file has "Build" and "Test" links
  above it.

The compilation database is generated locally and gitignored. Create it once
after cloning:

```bash
bazel run //tools:refresh_compile_commands
```

After that, the `emeraldwalk.RunOnSave` extension regenerates it whenever a
`BUILD.bazel`, `MODULE.bazel`, or `.bzl` file is saved.
