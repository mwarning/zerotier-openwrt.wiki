To create a ZeroTier network you can use any controller either your own or
the [official ZeroTier controller][ZT-controller], our advice is to use the
[official one][ZT-controller] initially to avoid configuration errors.

In our examples the ZeroTier network is `172.28.28.0/24` with router IP
`172.28.28.1` and the local network is `192.168.1.0/24` with router IP
`192.168.1.1`.

Once we have accessed the ZeroTier controller we will click on the _Create
a network_ button which will generate a network ID that we will configure as
follows.

```
ZeroTier Controller
-------------------
Network ID: 17d709436cd2ee29
 IPv4 Auto-Assign (advanced)
  [x] Auto-Assign from Range: 172.28.28.1-172.28.28.255
 Managed Routes:
  172.28.28.0/24   (LAN)
  192.168.1.0/24   (172.28.28.1)
 IPv6 Auto-Assign
  [ ] ZeroTier RFC4193 (/128 for each device)
  [ ] ZeroTier 6PLANE (/80 routable for each device)
  [ ] Auto-Assign from Range
```

Note that the network ID is different for each network and is generated when
the network is created, so you will need to make a note of yours as we will
use it later.

Some screenshots of this configuration are shown below:

![Network ID](https://user-images.githubusercontent.com/572924/233325071-a219c0bc-d207-44c7-8fae-d70098fc4ebc.png)
![Managed Routes](https://user-images.githubusercontent.com/572924/233326963-e0b5a895-ae5c-4436-87b0-1ece38d86377.png)
![IP Auto-assign](https://user-images.githubusercontent.com/572924/233326767-a0cb4311-7011-4d41-8a77-bc19fee886f5.png)

**Warning**: Do not forget to configure the route for the `192.168.1.0/24`
network through `172.28.28.1` if you want the hosts of your ZeroTier network
to be able to communicate with the hosts of your local network.

Now that you have the network created, you can configure ZeroTier in
OpenWrt:

* [For ZeroTier versions 1.14.1 or newer][ZT-OpenWrt]
* [For ZeroTier versions 1.14.0 or older][ZT-OpenWrt-older]

[ZT-controller]: https://my.zerotier.com
[ZT-OpenWrt]: Configure-ZeroTier-on-OpenWrt
[ZT-OpenWrt-older]: Configure-older-ZeroTier-on-OpenWrt
