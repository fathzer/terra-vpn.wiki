The *permanent* VPS provider is a fake provider.  
It means it does not manage the creation/deletion of the VPS. You'll have to do it yourself. 

Nevertheless, it could be very useful particularly if you want to test a new provider without writing a new VPS provider module, or if you want to perform tests without creating/deleting a VPS each time (that can be time consuming and (relatively) expensive).


### Default values

```json
{
    "ssh_user": "root"
}
```

### Configuration

- `ip`: The IP address of the VPS


### Example for OVH

```json
{
    "vps" : {
        "providerId": "permanent",
        "config": {
            "ssh_user": "debian",
            "ip": "145.239.135.93"
        }
    },
    ...
}
```

