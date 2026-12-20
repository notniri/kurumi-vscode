# Kurumi for VS Code

Official language support for the [Kurumi](https://kurumi.run) programming language in Visual Studio Code and Code OSS.

Target language version: **Kurumi 0.1.0-alpha.1**.

## Features

- File association for `.krm` files (`kurumi` language ID) with the official Kurumi file icon.
- TextMate syntax highlighting matching the `0.1.0-alpha.1` lexer, parser, and grammar:
  - Line comments (`//`)
  - Single-line UTF-8 string literals and valid escape sequences (`\"`, `\\`, `\n`, `\r`, `\t`, `\0`)
  - Keywords (`fn`, `let`, `var`, `if`, `else`, `return`)
  - Primitive types (`int`, `i64`, `bool`, `str`, `unit`)
  - Boolean (`true`, `false`) and decimal integer literals
  - Operators (`->`, `+=`, `||`, `&&`, `==`, `!=`, `<=`, `>=`, `<`, `>`, `=`, `!`, `+`, `-`, `*`, `/`, `%`)
  - Function declarations, typed parameters, user function calls, and the built-in `print` function
- Bracket matching, auto-closing pairs (`{}`, `()`, `""`), indentation rules, and code folding.
- Snippets for currently supported language constructs (`main`, `fn`, `fnr`, `let`, `lett`, `var`, `vart`, `if`, `ife`, `print`, `ret`).

## Scope and Limitations

This extension is declarative and lightweight, with no executable JavaScript or runtime dependencies.

It only highlights syntax supported by Kurumi `0.1.0-alpha.1`. Planned post-alpha features (such as modules, `struct`, `match`, `Option`/`Result`, block comments, and string interpolation), as well as Language Server Protocol (LSP) diagnostics, semantic completion, and debugging, are not included in this release.

## Local Installation

Install from a packaged `.vsix` file:

```sh
# VS Code
code --install-extension kurumi-0.1.0.vsix

# Code OSS
code-oss --install-extension kurumi-0.1.0.vsix
```

## Links

- [Official Website](https://kurumi.run)
- [Kurumi Documentation](https://kurumilang.gitbook.io/kurumi-docs)
- [Source Repository](https://github.com/notniri/kurumi-vscode)
- [Issue Tracker](https://github.com/notniri/kurumi-vscode/issues)
- Maintainer: [@notniri](https://github.com/notniri)

## License

Dual-licensed under [MIT](LICENSE-MIT) OR [Apache-2.0](LICENSE-APACHE).
