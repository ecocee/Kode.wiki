<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# JSON

## In this article

- [Parsing](#parsing)
- [Building](#building)
- [Modules](#modules)
- [Notes](#notes)

Kode parses and builds JSON through the `json` module and the `Json` type. There
is no external JSON library to add.

## Parsing

```
doc = json_parse("{\"name\":\"Asha\",\"tags\":[\"ai\"]}")
print(doc["name"].as_string())
print(doc["tags"][0].as_string())
print(doc["tags"].len())
print(doc.encode())
```

`json_parse(text)` returns a `Json` value and raises an error for invalid JSON. A
`Json` value is immutable and has a `kind: JsonKind` field (`Null`, `Bool`, `Int`,
`Float`, `Str`, `List`, `Map`) plus these methods: `is_null()`, `as_bool()`,
`as_int()`, `as_float()`, `as_string()`, `as_list()`, `as_map()`, `len()`,
`has(key)` and `encode()`. An accessor raises an error when the value has a
different kind. `j["key"]` and `j[i]` read a child and raise an error when it is
missing.

## Building

```
out = json_map({
    "id": json_int(1),
    "tags": json_list([json_string("a"), json_string("b")]),
    "ok": json_bool(true),
    "none": json_null()
})
```

Build values with `json_null()`, `json_bool(b)`, `json_int(i)`, `json_float(f)`,
`json_string(s)`, `json_list([Json])` and `json_map({string: Json})`. Maps keep
insertion order, so `encode()` output is predictable. Integers must fit in `int`;
floats must be finite. Nesting is limited to 256 levels.

## Modules

The library is also reachable with Python-style names:

```
data = json.parse(text)
print(json.stringify(data))
```

`json` functions: `parse`, `stringify`, `object`, `null`, `bool`, `int`,
`float`, `string`, `list`, `map`.

## Notes

- `json_obj()` returns an empty `{string: Json}` to fill key by key.
- Column values from PostgreSQL keep their type where JSON has one: `bool`,
  `int2`/`int4`/`int8`/`oid` and `float4`/`float8` arrive as `bool`, `int` and
  `float`; NULL is `json.null()`; every other type arrives as the text PostgreSQL
  sent.
- `req.json()` parses an HTTP request body and raises a catchable error when it
  is not JSON.
