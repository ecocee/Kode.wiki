<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Concurrency

## In this article

- [Tasks and channels](#tasks-and-channels)
- [Channels](#channels)

## Tasks and channels

```kode
jobs: Channel<int> = channel()

fn produce(out: Channel<int>) {
    for i in 0..3 {
        send(out, i)
    }
}

t = spawn produce(jobs)
print(recv(jobs), recv(jobs), recv(jobs))   # recv waits for a value
await t
close(jobs)
```

- `send` queues without blocking, `recv` waits, `close` is idempotent.
- A task may take plain values and channels as parameters.
- `spawn` starts a task; `await` waits for it to finish.

## Channels

```kode
ch = channel()            # Channel<T>, type inferred from use
```

Channels are typed: `Channel<int>`, `Channel<string>`.