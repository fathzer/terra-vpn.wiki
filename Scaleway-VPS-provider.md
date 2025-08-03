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


### Notes:
- Availabilty zones:
Scaleway API does not have any end points to get the list of available zones. The list of available zones is hard coded in the provider and is "fr-par-1,fr-par-2,fr-par-3,nl-ams-1,nl-ams-2,nl-ams-3".  
If this list change in the future and the provider can't be updated you can change it using the `scaleway.regions` system property. It should be a comma separated list of availabilty zones.
