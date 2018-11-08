## Prerequisites

These programs/libraries are required for Pagermon Client to work

* [RTL-SDR](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/) - RTL-SDR tools/libraries to access RTL-SDR dongle
* [RTL-SDR dongle] - You can get these from Ebay or other stores (Has to have RTL2832U chip)
* [nodejs](https://nodejs.org/) - JavaScript Programming Language **(Only if installing separate from server)** 
* [npm](https://www.npmjs.com/) - Javascript Package Manager **(Only if installing separate from server)**
* [Git Client](https://git-scm.com/) - Github.com client for getting source code **(Only if installing separate from server)**

## Installing Pagermon Client

1) Run the following commands from Terminal:
``` 
cd pagermon/client
npm install
```
2) edit reader.sh and edit frequency and rtl_device number

```
rtl_fm -d 0 -E dc -F 0 -A fast -f 148.5875M -s22050 - |
multimon-ng -q -b1 -c -a POCSAG512 -f alpha -t raw /dev/stdin |
node reader.js
```

```-d 0```- change this to your rtl_device number using rtl_test

```-f 148.5875M``` - change this to the frequency you are decoding

## Configuring Pagermon Client


