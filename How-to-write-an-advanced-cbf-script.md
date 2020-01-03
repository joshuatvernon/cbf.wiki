



Simple scripts are made up of _options_ and _commands_.
1. The first tag is required and is the scripts name
2. `options` tags are used to store lists of more `options` or `command`'s
3. `command` tags are used to store one or many strings containing shell commands
4. `variables` tags are used to prompt the user for variables to be replaced in a command 
5. `message` tags are used to store messages that are printed to stdout when an option or command is selected
6. `directory` tags are used to set where a command should be ran. When a command is ran, __CBF__ recursively searches for the commands set directory or closest set parent `directory` tag

### Using `yml`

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

### Usage

Save it to `cbf`
```sh
$ cbf -s hello.json
```

Run it with `cbf`
```sh
$ cbf -r hello
```