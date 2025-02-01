# µlsp wiki

## Development tips

* To debug issues start micro with the `-debug` flag and run `tail -f log.txt` in another terminal to see what's happening in real time (you may want to add or comment out some `log()` calls)
* Try to follow the LSP specification, but note that different language servers may interpret the spec slightly differently so it's good to test with multiple different language servers.

## Useful links for developers:

* [micro plugins.md](https://github.com/zyedidia/micro/blob/master/runtime/help/plugins.md)
* [micro internal documentation](https://pkg.go.dev/github.com/zyedidia/micro/v2/internal)
* [LSP specification](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/)
* [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig/tree/master/lua/lspconfig/server_configurations) (tons of server configurations)
