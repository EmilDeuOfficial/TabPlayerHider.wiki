# Permissions

## Permission Nodes

| Permission | Description | Default |
|---|---|---|
| `tabplayerhider.admin` | Access to all `/tph` subcommands | `op` |

TabPlayerHider uses a single permission node. There are no per-subcommand permissions.

---

## LuckPerms

Grant the permission to a group:

```
/lp group admin permission set tabplayerhider.admin true
```

Grant it to a specific player:

```
/lp user Steve permission set tabplayerhider.admin true
```

Revoke it:

```
/lp group admin permission unset tabplayerhider.admin
```

---

## plugin.yml Inheritance

The permission is declared in `plugin.yml` as:

```yaml
permissions:
  tabplayerhider.admin:
    description: Access to all /tph commands
    default: op
```

`default: op` means server operators have access automatically. Non-op players need the permission granted explicitly via a permissions plugin.
