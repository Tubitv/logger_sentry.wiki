## use exception option

```elixir
Logger.error("some error", exception: Exception)
```

## use stacktrace option

```elixir
Logger.error("some error", stacktrace: System.stacktrace())
``` 

## use fingerprint for aggregation

```elixir
Logger.error("some error", fingerprint: ["error_category_1", "error_category_2"])
```

## use extra for error parameters

```elixir
Logger.error("some error", extra: %{params: %{}, level: "", error: "detailed_error_information"})
```