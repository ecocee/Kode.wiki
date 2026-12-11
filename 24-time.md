<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Time

## In this article

- [Built-ins](#built-ins)
- [Module form](#module-form)
- [Example](#example)

Time functions are available both as built-ins and through the `time` module.

## Built-ins

- `sleep(ms)` — pause for the given number of milliseconds.
- `now_ms()` — current time in milliseconds since the epoch.

## Module form

```
now = time.now_ms()
time.sleep(100)
```

`time` module functions: `now_ms`, `sleep`.

## Example

```
start = now_ms()
sleep(250)
elapsed = now_ms() - start
print(elapsed)
```
