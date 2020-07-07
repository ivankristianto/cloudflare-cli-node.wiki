## Get Minify Settings

Get zone minify settings. See api doc here: https://api.cloudflare.com/#zone-settings-get-minify-setting

**Command**: `cf zones settings minify <zone>`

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
- `cf zones settings minify example.com`
- `cf zones settings minify example.com --format=json`

---

## Update Minify Settings

Update zone minify settings. See api doc here: https://api.cloudflare.com/#zone-settings-get-minify-setting

**Command**: `cf zones settings minify <zone> --value=<value>`

**Samples**:
- `cf zones settings minify example.com --value {\"css\":\"on\", \"html\":\"on\", \"js\":\"on\"}`