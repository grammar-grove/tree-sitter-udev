# tree-sitter-udev

[![CI](https://github.com/grammar-grove/tree-sitter-udev/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-udev/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for udev rules files, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

The grammar starts from the source files of
[tree-sitter-grammars/tree-sitter-udev](https://github.com/tree-sitter-grammars/tree-sitter-udev) at commit
`2fcb563a4d56a6b8e8c129252325fc6335e4acbf`. Upstream history was not carried over, because its tests copy rule files under other licenses, and the
tests here were written anew. The repository is not a fork: do not merge upstream into it.

## Known limitations

- The comma between two key-value pairs is required, although udev accepts rules without it.
- The `i"..."` prefix for case-insensitive matching is not parsed.
- A comment between the lines of a continued rule is an error.
- Line endings must be LF; CRLF files parse with errors.
- A value with a missing closing quote can run on into the following lines.
- Substitutions such as `$name` inside `SYSCTL{...}` are not parsed.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream author's copyright retained.
