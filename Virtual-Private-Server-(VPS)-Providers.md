## Common configuration variables

The following variables are common to all VPS providers:

- `vps_zone`: The zone where the VPS will be deployed
- `vps_instance_type`: The type of the VPS instance
- `vps_root_volume_size_gb`: The size of the root volume in GB.

All providers define default values for these variables. You can override in your json configuration file.

## Comparison tables (update 2025-06-17)

| Provider | Free outbound traffic (TBytes/month) | Price per hour | 
| --- | --- | --- |
| [DigitalOcean](DigitalOcean-VPS-provider) | 0.5 | $0.004 |
| [Scaleway](Scaleway-VPS-provider) | unlimited | €0.0137 |

The outbound traffic may depend on the instance type.

| Provider | Countries | 
| --- | --- |
| [DigitalOcean](DigitalOcean-VPS-provider) |  au, ca, de, gb, in, nl, sg, uk, us| 
| [Scaleway](Scaleway-VPS-provider) | fr, nl (1), pl | 

(1) Netherlands datacenter delivers French IP addresses.

Here is the [table of country codes](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2).

**WARNING**: Cheapest instances could not be available in all zones.

## The ones that probably will be added in the future

### Vultr
Very low prices with a lot of available countries.

### Hetzner
Very low prices, but not a lot of countries proposed.


## The ones that could be in the list ... but were rejected.

### Google Cloud and AWS
Obviously, they are the market leaders, but their IP traffic is really too expensive to host a VPN.

### OVH
Really, as I (the owner of the project) am French, I was tempted to use french providers (with of course a large choice of countries to host the VPS). OVH is well known, but after one day trying to configure it with outdated documentation, I gave up.  
I also discvered later that some of the IP allocated to server in foreign countries are French (I had the case in WAW1 zone).

### Linode
Linode is known as a good provider, but they refused all credit cards (incredible but true).




