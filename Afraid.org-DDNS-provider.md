[afraid.org](https://freedns.afraid.org/) is a free DDNS provider.

It proposes a free account with 1 subdomain to choose in a large list of domains.

Something that can drive you crazy after you logged out, the login screen is hidden under `Subdomains` in left sidebar.

### Configuration

- `afraid_token`: The token to use to update the DDNS.

Obtaining this token is, unfortunately, not very easy. You need to log in to the [afraid.org](https://freedns.afraid.org/) website, then go to the `Dynamic DNS` page, and then copy the `Direct URL` link near your subdomain at the bottom of the page. Then paste the link in a text editor, or in your browser address bar, and copy the token displayed in the URL (The url looks like `https://freedns.afraid.org/dynamic/update.php?your_token`).
