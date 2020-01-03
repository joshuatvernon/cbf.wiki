Simple scripts are made up of _options_ and _commands_.
1. The first tag is required and is the scripts name
2. _options_ are stored as keys
3. _commands_ are stored as values

### Using `yaml`

1. Choose a name for your CLI e.g. `hello`
2. Add an _option_ for users to select to run the _command_
3. That's it 😊

```yaml
hello:
  world: "echo 'Hello, world!'"
  mars: "echo 'Hello, mars!'"
  jupiter: "echo 'Hello, jupiter!'"
```

### Using `json`

1. Choose a name for your CLI e.g. `hello`
2. Add an _option_ for users to select to run the _command_
3. Wrap it all in some braces 😊

```json
{
  "hello": {
    "world": "echo 'Hello, world!",
    "mars": "echo 'Hello, mars!",
    "jupiter": "echo 'Hello, jupiter!"
  }
}
```

You can fine more example advanced scripts [here](https://github.com/joshuatvernon/cbf/tree/master/examples/simple).

### Usage

Save it to `cbf`
```sh
$ cbf -s hello.json
```

Run it with `cbf`
```sh
$ cbf -r hello
```