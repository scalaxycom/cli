## scalaxy account update

Update account profile

### Synopsis

Update the full name on your account.

The email address cannot be changed from the CLI; use the web dashboard.

```
scalaxy account update [flags]
```

### Examples

```
  scalaxy account update --name "Jane Doe"
```

### Options

```
  -h, --help          help for update
      --name string   New full name for the account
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

* [scalaxy account](./scalaxy_account.md)	 - Manage your account profile

