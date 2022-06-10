# AnycastIP API

**This API reference provides information on the specific endpoints available through the API, their parameters, and their response data format.**

## Authentication

The AnycastIP API requires basic authentication using an email address and API token
```
Authorization: Basic c25lYWt5IGJhc3RhcmQ=
```

## API reference

### Networks

**List networks**
```
GET https://rage4.com/AnycastAPI/ListNetworks
```
Returns JSON array of network objects
```
[
	{
		"id": 1,
		"name": "73lorprql9",
		"subnet_ip4": "172.30.0.0/24",
		"subnet_ip6": "fd00:dead:c0de:cafe::/120",
		"as_num": 65000,
		"md5": "f347290a1231231231235f525dd81565",
		"is_active": true,
		"created": "2019-11-29T09:47:59"
	}
]
```

**Create network**
```
GET https://rage4.com/AnycastAPI/CreateNetwork
```
Returns JSON representation of newly created network object
```
{
	"id": 1,
	"name": "73lorprql9",
	"subnet_ip4": "172.30.0.0/24",
	"subnet_ip6": "fd00:dead:c0de:cafe::/120",
	"as_num": 65000,
	"md5": "f347290a1231231231235f525dd81565",
	"is_active": true,
	"created": "2019-11-29T09:47:59"
}
```

**List network traffic**
```
GET https://rage4.com/AnycastAPI/ListNetworkTraffic/?network=<int, required>&period=<datetime, optional>
```
Returns the JSON array of network traffic objects
```
[
	{
		"period": "2022-03-01T00:00:00",
		"bytes_in": 118,
		"bytes_out": 0,
		"bytes_total": 118
	},
	{
		"period": "2022-05-01T00:00:00",
		"bytes_in": 240,
		"bytes_out": 0,
		"bytes_total": 240
	}
]
```

### Network nodes

**List nodes**
```
GET https://rage4.com/AnycastAPI/ListNodes/?network=<int, required>
```
Returns the JSON array of node objects
```
[
	{
		"addr_zt": "27ffffffff",
		"addr_ip4": "172.30.0.1",
		"addr_ip6": "fd00:dead:c0de:cafe::1",
		"is_active": true,
		"region": "ams",
		"region_name": "Amsterdam, Netherlands",
		"region_active": true
	}
]
```

**Create node**
```
GET https://rage4.com/AnycastAPI/CreateNode/?network=<int, required>&zerotier=<string, required>&code=<string, required>
```
Returns the JSON representation of the newly created node object. For the `code` parameter value please refer to the [List regions](https://github.com/rage4/AnycastIP/wiki/AnycastIP-API#regions) method.
```
{
	"addr_zt": "27ffffffff",
	"addr_ip4": "172.30.0.1",
	"addr_ip6": "fd00:dead:c0de:cafe::1",
	"is_active": true,
	"region": "ams",
	"region_name": "Amsterdam, Netherlands",
	"region_active": true
}
```

**Delete node**
```
GET https://rage4.com/AnycastAPI/DeleteNode/?network=<int, required>&zerotier=<string, required>
```
Returns the JSON object
```
{
	"status": true,
	"id": 1,
	"error": null
}
```

### Addresses

**List addresses**
```
GET https://rage4.com/AnycastAPI/ListAddresses/?network=<int, required>
```
Returns the JSON array of address objects
```
[
	{
		"addr": "192.0.2.1/32",
		"is_active": true,
		"created": "2019-11-29T09:48:08",
		"removed": null
	},
	...
	{
		"addr": "2001:db8:1::1/128",
		"is_active": true,
		"created": "2019-11-29T09:48:21",
		"removed": null
	}
]
```

**Create address**
```
GET https://rage4.com/AnycastAPI/ListAddresses/?network=<int, required>&subnet=<int, required>
```
Returns the JSON representation of the newly created address object. For the `subnet` parameter value please refer to the [List subnets](https://github.com/rage4/AnycastIP/wiki/AnycastIP-API#subnets) method.
```
{
	"addr": "192.0.2.1/32",
	"is_active": true,
	"created": "2019-11-29T09:48:08",
	"removed": null
}
```

**Delete address**
```
GET https://rage4.com/AnycastAPI/DeleteAddress/?network=<int, required>&address=<int, required>
```
Returns the JSON object
```
{
	"status": true,
	"id": 1,
	"error": null
}
```

### Subnets

**List subnets**
```
GET https://rage4.com/AnycastAPI/ListSubnets
```
Returns the JSON array of subnet objects
```
[
	{
		"id": 1,
		"addr": "192.0.2.0/24",
		"is_active": true
	},
	...
	{
		"id": 5,
		"addr": "2001:db8:1::/48",
		"is_active": true
	}
]
```

### Regions

**List regions**
```
GET https://rage4.com/AnycastAPI/ListRegions
```
Returns the JSON array of region objects
```
[
	{
		"code": "ams",
		"name": "Amsterdam, Netherlands",
		"is_active": true
	},
	...
	{
		"code": "fra",
		"name": "Frankfurt, Germany",
		"is_active": true
	}
]
```
