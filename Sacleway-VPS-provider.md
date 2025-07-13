A french provider, probably not the best choice ... but I started the project on their platform.

Pros:
- Outbound traffic is free, with no limit (Only bandwith is limited, beginning at 100Mbs for cheapest instance).
- Not so expensive for the cheapest instance (€0.0046/hour).

Cons:
- Very few locations (only 3 countries and, currently (2025-06-17), their IP addresses delivered for their Netherlands datacenter are French IPs!).
- The cheapest instance is not available in all zones.

### Default values

```json
{
    "region": "pl-waw-2",
    "instance_type": "STARDUST1-S",
    "root_volume_size_gb": 10
}
```

### Configuration

- `access_key`: Your Scaleway access key
- `secret_key`: Your Scaleway secret key
- `project_id`: Your Scaleway project id
- `ssh_key_name`: The name of the SSH key to use (It should be registered on Scaleway console)
