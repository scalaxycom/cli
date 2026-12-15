## scalaxy servers list

List servers in a project

```
scalaxy servers list [flags]
```

### Options

```
      --all             Fetch all pages
  -h, --help            help for list
      --limit int       Maximum number of results to return
      --search string   Search hostname, IP, or server ID
      --status string   Filter by server status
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

* [scalaxy servers](./scalaxy_servers.md)	 - Manage servers

