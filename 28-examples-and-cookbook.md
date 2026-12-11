<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Examples and cookbook

Short recipes for common tasks. Each is a complete program you can save and run
with `kode run file.kode`.

## Read and print a file

```
print(read_file("notes.txt"))
```

## Count lines in a file

```
lines = read_file("notes.txt").lines()
print(lines.size())
```

## List a directory recursively

```
fn walk(dir: string) {
    for path in read_dir(dir) {
        if is_dir(path) { walk(path) }
        else if is_file(path) { print(path) }
    }
}
walk(".")
```

## HTTP GET

```
r = http_get("https://example.com/")
print(r.status, r.body.size())
```

## Serve a JSON endpoint

```
fn handle(method: string, path: string, body: string) -> string {
    if path == "/hello" { return "{\"ok\":true}" }
    throw Error(message: "not found", code: 404)
}
serve(8080, handle)
```

## Parse JSON and extract a field

```
doc = json_parse(read_file("data.json"))
print(doc["name"].as_string())
```

## Run a program and capture output

```
res = exec("ls", ["-la"], "")
print(res.code)
print(res.stdout)
```

## Sleep and time

```
start = now_ms()
sleep(100)
print(now_ms() - start)
```

## Build a string efficiently

```
sb = StringBuilder()
for i in 0..1000 {
    sb.push("x")
}
print(sb.build().size())
```

See `examples/` in the repository for more, including `examples/api.kode` and
`examples/scan.kode`.
