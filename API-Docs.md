QOS
====

```
GET /sim/qos
```

INPUT: NONE

```
{
  "benign": [
    {
      "google-ip": "10.142.15.209",
      "mac": "32:91:f9:1f:88:da",
      "insight": "0.3635",
      "host": "bella-h3"
    }
  ],
  "malicious": [
    {
      "google-ip": "10.142.15.215",
      "mac": "f6:18:98:3c:73:8e",
      "insight": "0.346556",
      "host": "bella-h7"
    }
  ]
}

```

Attack Stats
============

```
GET /sim/attack
```

INPUT: NONE

```
[
  {
    "google-ip": "10.142.15.215",
    "mac": "f6:18:98:3c:73:8e",
    "stats": "failure rate = 0f,s=0,15823",
    "host": "bella-h7"
  }
]
```

IDS Events
==========

```
GET /ids/events
```

Input
-----
ids_min_id: number
ips_min_id: number

Example Output:
```

/ids/events/?ids_min_id=8&ips_min_id=8

{
  "ids": [
    {
      "sig_name": "ICMP Test detected",
      "sid": 1,
      "ip_len": 84,
      "ip_dst": 1249742193,
      "ip_src": 3523215480,
      "sig_id": 513,
      "ip_id": 63178,
      "cid": 8
    },
    {
      "sig_name": "ICMP Test detected",
      "sid": 1,
      "ip_len": 84,
      "ip_dst": 1249742193,
      "ip_src": 3523215480,
      "sig_id": 513,
      "ip_id": 63400,
      "cid": 9
    },
    {
      "sig_name": "ICMP Test detected",
      "sid": 1,
      "ip_len": 84,
      "ip_dst": 1249742193,
      "ip_src": 3523215480,
      "sig_id": 513,
      "ip_id": 63458,
      "cid": 10
    }
  ],
  "ips": [
    {
      "sig_name": "ICMP Test detected",
      "sid": 1,
      "ip_len": 84,
      "ip_dst": 177082322,
      "ip_src": 1249742180,
      "sig_id": 523,
      "ip_id": 0,
      "cid": 8
    },
    {
      "sig_name": "ICMP Test detected",
      "sid": 1,
      "ip_len": 84,
      "ip_dst": 1249742180,
      "ip_src": 177082322,
      "sig_id": 523,
      "ip_id": 203,
      "cid": 9
    },
    {
      "sig_name": "ICMP Test detected",
      "sid": 1,
      "ip_len": 84,
      "ip_dst": 177082322,
      "ip_src": 1249742180,
      "sig_id": 523,
      "ip_id": 0,
      "cid": 10
    }
  ]
}

```

toggle VN
===================

/vnet/reassign/?host=bella-h1

```
{
    "status": "OK"
}
```

Get VN
===================

/vnet/get/?host=

```
{
    "net": "vnet1"
}
```
