QOS
====

no input

```
{
    "benign": [{
        "mac": "xx:xx:xx",
        "name": "fuck ezz",
        "insight": 0.38
    }],

    "malicious: [
        // same
    ]
}
```

IDS Events
==========

/ids/events

no input

just try:
```
curl 35.227.51.231:8080/ids/events/
```

Reassign VN
===================

/vnet/reassign/?mac=xx:xx:xx:xx&net=vnet1

```
{
    "status": "OK"
}
```
