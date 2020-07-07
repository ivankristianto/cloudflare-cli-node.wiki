## Get Always Use HTTPS Settings

Get zone always use HTTPS settings. See api doc here: https://api.cloudflare.com/#zone-settings-get-always-use-https-setting

**Command**: `cf zones settings always_use_https <zone>`

**Options**:
```
Options:
  --version    Show version number                                                                             [boolean]
  --help       Show help                                                                                       [boolean]
  --format     Format the output, value: table, string, json, list                                              [string]
  --separator  Separator value when the output format is string                                  [string] [default: " "]
  --value      Set the value, in json format                                                                    [string]
  --fields     Fields to return                                                        [string] [default: "css,html,js"]
```

**Samples**:
- `cf zones settings always_use_https example.com`
- `cf zones settings always_use_https example.com --format=json`

---

## Update Always Use HTTPS Settings

**Command**: `cf zones settings always_use_https <zone> --value=<value>`

**Samples**:
- `cf zones settings always_use_https example.com --value=off`
- `cf zones settings always_use_https example.com --value=on`