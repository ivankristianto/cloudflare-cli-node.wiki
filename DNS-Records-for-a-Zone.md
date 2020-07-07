## Commands

## List DNS Records

List, search, sort, and filter a zones' DNS records.

**Command**: `cf dns list <zone>`

**Options**:
```
Options:
  --version    Show version number                                                                         [boolean]
  --help       Show help                                                                                   [boolean]
  --format     Format the output, value: table, string, json, list                                          [string]
  --separator  Separator value when the output format is string                              [string] [default: " "]
  --fields     Fields to return                                   [string] [default: "id,type,name,content,proxied"]
  --content    DNS record content, ex: 1.1.1.1                                                              [string]
  --name       DNS record name, ex: sub1.example.com                                                        [string]
  --perPage    Number of zones per page                                                                [default: 20]
  --page       Page number of paginated results                                                         [default: 1]
  --order      Field to order zones by                                                    [string] [default: "name"]
  --direction  Direction to order zones                                                    [string] [default: "asc"]
  --status     Status of the zone                                                       [string] [default: "active"]
  --type       DNS record type, valid values: A, AAAA, CNAME, TXT, SRV, LOC, MX, NS, SPF, CERT, DNSKEY, DS, NAPTR,
               SMIMEA, SSHFP, TLSA, URI                                                                     [string]
```

**Api Doc**: https://api.cloudflare.com/#dns-records-for-a-zone-list-dns-records

**API Response object from Cloudflare API:**
```
{
  "success": true,
  "errors": [],
  "messages": [],
  "result": [
    {
      "id": "372e67954025e0ba6aaa6d586b9e0b59",
      "type": "A",
      "name": "example.com",
      "content": "198.51.100.4",
      "proxiable": true,
      "proxied": false,
      "ttl": 120,
      "locked": false,
      "zone_id": "023e105f4ecef8ad9ca31a8372d0c353",
      "zone_name": "example.com",
      "created_on": "2014-01-01T05:20:00.12345Z",
      "modified_on": "2014-01-01T05:20:00.12345Z",
      "data": {},
      "meta": {
        "auto_added": true,
        "source": "primary"
      }
    }
  ]
}
```

**Samples**:
- `cf dns list example.com`
- `cf dns list example.com --perPage=2 --page=3`
- `cf dns list 372e67954025e0ba6aaa6d586b9e0b59`
- `cf dns list example.com --name=sub1.example.com --fields=id`
- `cf dns list example.com --type=A`
- `cf dns list example.com --type=CNAME`



## Create DNS Record

Create a new DNS record for a zone. See the record object definitions for required attributes for each record type.

**Command**: `cf zones create <zone>`

**Api Doc**: https://api.cloudflare.com/#dns-records-for-a-zone-create-dns-record

**API Response object from Cloudflare API:**
```
{
  "success": true,
  "errors": [],
  "messages": [],
  "result": {
    "id": "372e67954025e0ba6aaa6d586b9e0b59",
    "type": "A",
    "name": "example.com",
    "content": "198.51.100.4",
    "proxiable": true,
    "proxied": false,
    "ttl": 120,
    "locked": false,
    "zone_id": "023e105f4ecef8ad9ca31a8372d0c353",
    "zone_name": "example.com",
    "created_on": "2014-01-01T05:20:00.12345Z",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "data": {},
    "meta": {
      "auto_added": true,
      "source": "primary"
    }
  }
}
```

**Samples**:
- `cf dns create example.com --type=A --name=sub1 --content=1.2.3.4`
- `cf dns create example.com --type=MX --name="example.com" --content=example.com`
- `cf dns create example.com --type=TXT --name="example.com" --content="v=spf1 +a +mx +ip4:1.2.3.4 ~all"`