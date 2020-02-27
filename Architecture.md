## Servers
We would like to build this on top of [Packet](http://packet.com)'s very inexpensive t1.small.x86 servers.

## Container Platform
Every server will be part of a K8s cluster (Thinking [k3s](http://k3s.io)). Every location will have it's own K8s cluster

## Persistence
We would like to use [YugaByteDB](https://www.yugabyte.com/) to be the back-end database for this project, it should allow very fast reads locally and pretty good distribution time for records globally.

## Networking
### Local
Every server will be on the public internet and will be behind a pair of a global BGP anycast IPv4 addresses.
### Remote
We would like to use [Submariner](http://submariner.io/) to interconnect the K8s clusters. This will allow for encrypted traffic between each cluster. YugaByteDB will use this to replicate data. 

## API Layer
We would like to write the APIs in [Fission](http://fission.io). We really like Fission and would like to see if it'll fit our needs.

## API Gateway
In order to do rate limiting we'll need some sort of API Gateway. We're thinking about [Kong](https://github.com/Kong/kubernetes-ingress-controller) for this. We have zero experience with Kong so that'll be interesting. 

## DNS Servers
PowerDNS seems to be a good fit here. It should work as a simple stateless DNS server and get read all of it's records from YugaByteDB.