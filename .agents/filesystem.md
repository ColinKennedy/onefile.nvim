# Filesystem Paths

Always build paths with `vim.fs.joinpath(...)`, never by concatenating `"/"`
(or `"\\"`) onto a directory string.

```lua
-- Good
local path = vim.fs.joinpath(directory, name)
local undodir = vim.fs.joinpath(home, ".vim", "undodir")

-- Bad
local path = directory .. "/" .. name
local path = string.format("%s/%s", directory, name)
```

Why: tracked CI runs on Linux, macOS, and Windows, and `joinpath` handles
duplicate or missing separators consistently.

Not covered by this rule:

- Prefix checks such as `vim.startswith(path, root .. "/")`, which compare
  strings rather than build a path.
- Absolute roots passed as the first argument, e.g. `vim.fs.joinpath("/proc", pid, "cwd")`.
