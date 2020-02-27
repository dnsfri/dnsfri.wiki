# Goal / Vision 
My goal is to create a globally distributed DNS service that would allow an end user to create a DNS A (and/or AAAA) record by via a simple RestAPI call. This will allow anyone to then utilize LetsEncypt to secure your application without maintaining DNS infrastructure. (CNAMES, DNS Round Robin, & possibly other record types could be supported)

## Minimum API Requirements
You should be able to make a simple (unauthenticated) DNS record returned by making an POST call with no data. This should return a random word DNS record from the source IP address that made the call. That source IP will probably be rate limited for some time after each unauthenticated call. The DNS record will expire after some time as well. We'll probably have a mechanism for you to `renew` the record as long as the IP and Record match.

## Advanced API Requirements
If you want to make and API call and use a specific name, you will need to request an API token. This API token will then allow you to update your DNS records using that same token. These records will also expire after some time and you will need to `renew` them by making the same API POST call (But you could change the IP if needed).

## Custom Domains
We might experiment with users bringing custom domains. I'm not exactly sure how that will work yet... But it should be simple enough.

## Tools
I would like to create an maintain a Terraform Provider so that you can create a DNS record via Terraform.
I would also like to see if we can build in a "Dynamic DNS" plugin that works with most home routers to allow that to work as well.