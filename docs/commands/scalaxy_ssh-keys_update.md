## scalaxy ssh-keys update

Rename an SSH key

```
scalaxy ssh-keys update <key-id> [flags]
```

### Options

```
  -h, --help          help for update
      --name string   New name for the SSH key (required)
```

### Options inherited from parent commands

```
      --api-key string   API key for authentication
      --compact          Print JSON output on a single line (no effect on table or yaml)
      --debug            Enable debug mode
      --no-color         Disable colored output
      --org string       Organization context override
  -o, --output string    Output format: table, json, yaml (default from config, set with: scalaxy config set default-output; otherwise table)
      --project string   Project context override
  -q, --quiet            Suppress non-essential output
  -y, --yes              Skip confirmation prompts
```

### SEE ALSO

* [scalaxy ssh-keys](./scalaxy_ssh-keys.md)	 - Manage SSH keys

