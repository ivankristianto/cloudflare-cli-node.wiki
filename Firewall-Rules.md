## List Firewall Rules

List of zone firewall rules. See api doc here: https://developers.cloudflare.com/firewall/api/cf-firewall-rules/get/

**Command**: `cf firewall list <zone>`

**Options**:
```
Options:
  --version      Show version number                                                                           [boolean]
  --help         Show help                                                                                     [boolean]
  --format       Format the output, value: table, string, json, list                                            [string]
  --separator    Separator value when the output format is string                                [string] [default: " "]
  --description  Find rules that has case-insensitive text in description value                                 [string]
  --fields       Fields to return                                            [string] [default: "id,description,action"]
  --perPage      Number of zones per page                                                                  [default: 20]
  --page         Page number of paginated results                                                           [default: 1]
```

**Samples**:
- `cf firewall list example.com`
- `cf firewall list example.com --description=sg`

---

## Get Details of a Firewall Rule

Get details of a zone firewall rule. See api doc here: https://developers.cloudflare.com/firewall/api/cf-firewall-rules/get/

**Command**: `cf firewall get <zone> <firewallId>`

**Options**:
```
Options:
  --version    Show version number                                                                             [boolean]
  --help       Show help                                                                                       [boolean]
  --format     Format the output, value: table, string, json, list                                              [string]
  --separator  Separator value when the output format is string                                  [string] [default: " "]
  --fields     Fields to return      [string] [default: "id,description,paused,modified_on,filter.id,filter.expression,action"]
```

**Samples**:
- `cf firewall get example.com 69412a7c31944e1f9632bc7227919c72`
- `cf firewall get example.com 69412a7c31944e1f9632bc7227919c72 --fields=filter.expression,action`

---