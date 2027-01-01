# mcp-tenant-pair-cli

Commander-based CLI wrapper around `mcp-tenant-pair`. Useful for shell scripts, smoke tests, and inspecting a SQLite-backed pair store.

## Install

```sh
npm install -g mcp-tenant-pair-cli
# or use directly:
npx mcp-tenant-pair-cli --help
```

## Subcommands

```
pair create        --member <id> [--name <displayName>]
pair invite        --pair <id> --by <memberId> [--ttl <seconds>]
pair list-members  --pair <id>
member set-pref    --pair <id> --member <id> --key <k> --value <json>
state get          --pair <id> [--namespace <ns>]
state set          --pair <id> --by <memberId> --key <k> --value <json> [--namespace <ns>]
conflict list      --pair <id> [--namespace <ns>]
conflict resolve   --pair <id> [--namespace <ns>]
```

`--db <path>` works with every command and defaults to `./tenant-pair.sqlite` in the current working directory.

`--value` accepts JSON. Strings must be quoted: `--value '"pizza"'`. Numbers and arrays unquoted: `--value 42`, `--value '[1,2,3]'`.

## Example

```sh
mcp-tenant-pair-cli pair create --member alice
# {"pairId":"...","inviteToken":"...","expiresAt":"..."}
mcp-tenant-pair-cli state set --pair <id> --by alice --key tonight --value '"pizza"'
mcp-tenant-pair-cli state get --pair <id>
```

## License

MIT, Copyright (c) 2026 Matthias Meyer (StudioMeyer)
