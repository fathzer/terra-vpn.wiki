An American provider

Pros:
- A large choice of countries to host the VPS
- Good prices
- Very good documentation

Cons:
- The cheapest instance is not available in all zones.

### Default values

```json
{
    "region": "sfo3",
    "instance_type": "s-1vcpu-512mb-10gb",
}
```

### Configuration

#### User token

- `token`: Your DigitalOcean personnal access token

The documentation to create a token is available [here](https://docs.digitalocean.com/reference/api/create-personal-access-token/)

To reduce the risk of abuse, you should restrict the token to the following permissions, using the custom scope option, to only allow the following actions:

- Full access to `droplet`, `firewall` and `tag`
- Read access to `account`, `actions`, `regions`, `sizes` and `ssh_key`

The following permissions will be automatically proposed by the console, accept them:

- `image:read`, `snapshot:read` and `vpc:read`


#### SSH keys

- `ssh_key_name`: The name of the SSH key to use to connect to the VPS.

You need to [upload your public SSH key to DigitalOcean](https://docs.digitalocean.com/platform/teams/how-to/upload-ssh-keys/) before deploying the VPS.

The default key name is `odvpn`.

### Configuration example

```json
{
    "vps": {
        "provider": "digitalOcean",
        "config": {
            "token": "your_digitalocean_access_token",
            "ssh_key_name": "your_ssh_key_name",
        }
    },
    "ddns": {
        "provider": "afraid",
        "config": {
            "token": "your_afraid_token",
        }
    },
    "vpn": {
        "hostname": "your_hostname"
    }
}
```



