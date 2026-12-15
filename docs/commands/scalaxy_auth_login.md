## scalaxy auth login

Authenticate via the OAuth device flow or with an API key

### Synopsis

Authenticate via the OAuth device flow, or validate and store an API key.

With an API key, the key is checked against the API before it is saved.

```
scalaxy auth login [flags]
```

### Examples

```
  scalaxy auth login
  scalaxy auth login --api-key <value>
  scalaxy auth login --api-key-value <value>
  scalaxy auth login --with-api-key
```

### Options

```
      --api-key-value string   API key to validate and store
  -h, --help                   help for login
      --with-api-key           Prompt for an API key with masked input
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

* [scalaxy auth](./scalaxy_auth.md)	 - Manage authentication with the Scalaxy API

