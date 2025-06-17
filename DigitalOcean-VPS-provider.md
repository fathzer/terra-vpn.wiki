An american provider, with a large choice of countries to host the VPS, good prices and a very good documentation.

### Default values

```json
{
    "vps_zone": "sf03",
    "vps_instance_type": "s-1vcpu-512mb-10gb",
}
```
*vps_root_volume_size_gb* is not used by DigitalOcean.

### Configuration

#### User token

- `digitalocean_access_token`: Your DigitalOcean personnal access token

The documentation to create a token is available [here](https://docs.digitalocean.com/reference/api/create-personal-access-token/)

To reduce the risk of abuse, you should restrict the token to the following permissions, using the custom scope option, to only allow the following actions:

- Full access to `droplet`
- Read access to `account` and `ssh_key`

#### SSH keys

- `digitalocean_ssh_key_name`: The name of the SSH key to use to connect to the VPS.

You need to [upload your public SSH key to DigitalOcean](https://docs.digitalocean.com/platform/teams/how-to/upload-ssh-keys/) before deploying the VPS.

The default key name is `terravpn`.

### Configuration example

```json
{
    "name": "my-do-vpn",
    "vpsProvider": "digitalOceanVps",
    "ddnsProvider": "afraidDdns",
    "config": {
        "ddns_hostname": "your_hostname",
        "afraid_token": "your_afraid_token",
        "digitalocean_access_token": "your_digitalocean_access_token",
        "digitalocean_ssh_key_name": "your_ssh_key_name",
    },
    "sshKey": {
        "publicKey": "your_public_ssh_key",
        "privateKey": "your_private_ssh_key"
    }
}
```



