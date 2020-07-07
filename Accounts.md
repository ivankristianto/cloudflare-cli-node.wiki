## Commands

## List Accounts

List all accounts you have ownership or verified access to.

**Command**: `cf account list [--fields] [--format] [--perPage] [--page] [--order] [--direction]`

**Api Doc**: https://api.cloudflare.com/#accounts-list-accounts

**API Response object from Cloudflare API:**
```
{
  "success": true,
  "errors": [],
  "messages": [],
  "result": [
    {
      "id": "01a7362d577a6c3019a474fd6f485823",
      "name": "Demo Account",
      "settings": {
        "enforce_twofactor": false
      },
      "created_on": "2014-03-01T12:21:02.0000Z"
    }
  ]
}
```

**Optional Args:**
- `fields`: Choose what fields you want to show. Available: id, name, settings. enforce_twofactor, created_on
- `format`: Format the output, value: table, string, json, list

## Account Details

Get information about a specific account that you are a member of.

**Command**: `cf accounts get <accountId> [--fields] [--format]`

**Api Doc**: https://api.cloudflare.com/#accounts-account-details

**API Response object from Cloudflare API:**
```
{
  "success": true,
  "errors": [],
  "messages": [],
  "result": {
    "id": "01a7362d577a6c3019a474fd6f485823",
    "name": "Demo Account",
    "settings": {
      "enforce_twofactor": false
    },
    "created_on": "2014-03-01T12:21:02.0000Z"
  }
}
```

**Optional Args:**
- `fields`: Choose what fields you want to show. Available: id, name, settings. enforce_twofactor, created_on
- `format`: Format the output, value: table, string, json, list