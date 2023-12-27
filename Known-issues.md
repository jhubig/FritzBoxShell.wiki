Here you can find a list of known issues of the FritzBoxSHell script or also issues located in the Fritz!Box firmware from AVM.
Feel free to add your issues here. Thanks.

## Known issues of FritzBoxShell script
N/A

## Known issues of AVM Fritz!Box firmware

### WAN STATE exposes wrong TotalBytes in case of Wireguard VPN is actively used
Applicability: confirmed on Fritz!Box 7590 with firmware 7.57

reported by: [pbiering](https://github.com/pbiering)([here](https://github.com/jhubig/FritzBoxShell/issues/38#issue-2000275072))

Issue: using MRTG to display rates on the WAN interface the rates displayed for 7590 were approx. factor 2 to high, by retrieving following:
```
SoapAction:urn:dslforum-org:service:WANCommonInterfaceConfig:1#GetTotalBytesReceived
SoapAction:urn:dslforum-org:service:WANCommonInterfaceConfig:1#GetTotalBytesSent
```

Filed ticket to AVM R&D, received a response...known issue, will be fixed in one of the next releases.

Looks like the currrent exposed value is WAN+Wireguard, because value is correct if no traffic is running via Wireguard VPN.

