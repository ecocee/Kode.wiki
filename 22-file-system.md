<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# File system

## In this article

- [Files](#files)
- [Directories](#directories)
- [Module form](#module-form)

Kode reads and writes files and directories with built-in functions. There is no
external file library.

## Files

- `read_file(path)` — returns the file contents as a string; raises an error on
  failure.
- `write_file(path, text)` — writes text to a file; raises an error on failure.
- `is_file(path)` — `bool`; a path that does not exist, and a symbolic link, are
  neither.

## Directories

- `read_dir(path)` — `[string]`: every entry of the directory as a full path,
  sorted; raises an error when the directory cannot be read.
- `is_dir(path)` — `bool`; a path that does not exist, and a symbolic link, are
  neither.

Directory traversal is one level at a time: `read_dir` lists the entries of one
directory, and a program calls it again for each directory it wants to enter, so
it decides where to stop. `is_file` and `is_dir` read the path without following a
symbolic link, so a scan cannot loop on a link that points at its own parent.

```
fn walk(dir: string) {
    for path in read_dir(dir) {
        if is_dir(path) {
            walk(path)
        } else if is_file(path) {
            print(path)
        }
    }
}
```

See `examples/scan.kode` for a scanner that skips generated directories and
binary files before it descends.

## Module form

```
text = fs.read("notes.txt")
fs.write("out.txt", text)
for entry in fs.read_dir("src") { print(entry) }
```

`fs` module functions: `read`, `write`. They map to `read_file` and
`write_file`.
