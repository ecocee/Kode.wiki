<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Tutorials

## In this article

- [Hello world](#hello-world)
- [CLI tool](#cli-tool)
- [HTTP server](#http-server)
- [API with Router](#api-with-router)
- [PostgreSQL](#postgresql)

## Hello world

```kode
fn main() {
    print("Hello, Kode!")
}
```

```sh
kode run hello.kode
```

## CLI tool

```kode
fn main() {
    a = args()
    if a.len() == 0 {
        print("usage: tool <name>")
        exit(1)
    }
    print("hello", a[0])
}
```

## HTTP server

```kode
fn handle(method: string, path: string, body: string) -> string {
    if path == "/hello" { return "Hello from Kode" }
    throw Error(message: "not found", code: 404)
}

serve(8080, handle)
```

Run: `kode run server.kode -- 8080`, then `curl localhost:8080/hello`.

## API with Router

```kode
fn get_user(req: Request) -> Response {
    user = json_obj()
    user["id"] = json_int(req.params["id"].to_int())
    user["name"] = json_string("Asha")
    return Response.json(json_map(user))
}

routes = Router()
routes.get("/users/:id", get_user)
serve(8080, routes)
```

## PostgreSQL

```kode
db = pg.connect("postgres://user:pass@127.0.0.1:5432/app?sslmode=disable")
pg.exec(db, "create table t (id int, name text)")

rows = pg.query(db, "select id, name from t", [])
for row in rows["rows"].as_list() {
    print(row["id"].as_int())
}
pg.close(db)
```