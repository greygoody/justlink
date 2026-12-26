# justlink

A simple, project-local interface for discovering and resolving resources.

## Motivation

Tools like [just](https://github.com/casey/just) give project commands
a predictable home. Where should a newcomer look for a schema, a dataset
or a live issue query?

## Example

A project could name its resources in a file called `justlink`.

```toml
[links]
source = "./src/"
schema = "./schema.json"
issues = "https://github.com/example/project/issues"
```

Each project chooses its own names and destinations. See the
[resource index](justlink) for this repository's example.

## Design goals

- Keep references readable without installing software.
- Let people and programs use the same declarations.
- Point to the original resource so its owner can maintain it.
- Leave project organization to the project.

## Status

Experimental. The TOML example is provisional. No stable format or
command-line implementation is available.

## Contributing

[Open an issue](https://github.com/greygoody/justlink/issues) with a use case,
your current approach and its limitations. Existing solutions and simpler
alternatives are welcome.

## License

[MIT](LICENSE)
