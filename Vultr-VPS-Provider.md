An american provider, with a very large choice of countries to host the VPS, good prices, but documentation is not as good as expected (I found 2 hours how to deploy a market place application, the terraform plugin gives informations insconstistent with the documentation ... and nothing, even the ChatGPT advices worked).

### Default values

```json
{
    "zone": "ewr",
    "instance_type": "vc2-1c-0.5gb",
}
```
*root_volume_size_gb* is not used by Vultr.

The list of zones is available using their [API](https://www.vultr.com/api/#operation/get-zones).
The call is a GET on https://api.vultr.com/v2/regions which must be authenticated with your API token (see below).

Warning: all instance types are not available in all zones.

### Configuration

#### User token

- `token`: Your Vultr API token

You should first enable the API in your Vultr account and create a token.
Both are reachable from any page of Vultr console, under the `API` menu item beside your account name (top right corner) in the Vultr console.
The documentation to create a token is available [here](https://docs.vultr.com/reference/api/create-personal-access-token/)

To reduce the risk of abuse, you should restrict the token to the IP from where you will use the API.


#### SSH keys

- `ssh_key_name`: The name of the SSH key to use to connect to the VPS.

You need to upload your public SSH key to Vultr before deploying the VPS. You can do that using the `SSH keys` menu item beside your account name (top right corner) in the Vultr console.

The default key name is `terra-vpn`.

### Configuration example

```json
{
    "vps": {
        "provider": "vultr",
        "config": {
            "token": "your_vultr_access_token",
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



