## scalaxy update

Update the CLI to the latest version

### Synopsis

Download and install the latest version of the Scalaxy CLI from GitHub releases.

Drafts are always ignored; pre-releases are considered only when the running build is itself a pre-release.

```
scalaxy update [flags]
```

### Options

```
      --check-only       Only check for updates without installing
      --force            Force update even if already on the latest version
  -h, --help             help for update
      --version string   Specific version to install (e.g., v1.2.3)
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

* [scalaxy](./scalaxy.md)	 - Scalaxy Metal CLI — manage bare-metal servers

