# Nili REPL

A small interactive REPL for the [Nili language](https://www.nili-lang.org/).

This project is vibecoded.

## Run

Install Nili and make sure the `nili` command is on your PATH. From this directory, run:

```sh
nili run
```

Use `nili build` to build the executable and `nili test` to run the tests.

## Use

Enter Nili statements to run them. The REPL wraps statements in a temporary `func main()`. Function definitions can span multiple lines and remain available to later submissions. If you enter your own `func main()`, the REPL runs it when the closing brace is entered.

```nili
func double(x: int) -> int {
    return x * 2;
}
print(double(4));
```

Prefix a line with `!` to run a shell command, for example `!ls` or `!echo hello`. Type `exit` or press Ctrl+D to leave the REPL.
