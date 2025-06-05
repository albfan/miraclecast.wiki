***NOTE***: This is from WIP source PR

A front-end to control `miracle-wifid` and `miracle-dispd` you used to project screen and audio to WiFi-Display sink, eg. TV, miracast dongle or `miracle-sinkctl`.

Here is a example how you project your screen
```
$ miracle-dispctl -h
Usage:
  miracle-dispctl [OPTION...]

Help Options:
  -h, --help                                  Show help options
  --help-all                                  Show all help options
  --help-gapplication                         Show GApplication options

Application Options:
  -i, --interface=WNIC name                   name of wireless network interface
  -w, --wfd-subelems=device info subelems     device infomartion.  default: 000600001c4400c8
  -p, --peer-mac=peer MAC                     MAC address of target peer
  -x, --authority=display authority           authority to capture from display. default: XAUTHORITY environment variable
  -d, --display=display name                  display name.	default: DISPLAY environment variable
  -m, --monitor-num=monitor number            monitor number.  default: -1, primary monitor
  -a, --audio-device=audio device name        pulseaudio device name
  -b, --dont-borrow=don't borrow WNIC         do not acquire the ownership of WNIC before using it
  -r, --dont-return=don't release WNIC        do not release the ownership of WNIC after using it

$ G_MESSAGES_DEBUG=all miracle-dispctl -p 00:50:56:c0:00:08 -i wlx18a6f71ec0b4
```

`miracle-dispctl` will

1. Acquire the ownership of `wlx18a6f71ec0b4` from the Network Manager (disconnected from wireless AP)
1. Assign it to `miracle-wifid` (a temporary solution to co-exist with NM)
    1. Then it ask `miracle-wifid` to start P2P scanning
    1. Wait for the peer `00:50:56:c0:00:08` appearing
1. Check with `miracle-dispd` to see if `00:50:56:c0:00:08` is a sink, if so
    1. Ask `miracle-wifid` to form P2P group with the sink
1. Ask `miracle-dispd` wait for WiFi-Display session request from the sink and start streaming
1. Wait for session ending
    1. Unassign `wlx18a6f71ec0b4` from `miracle-wifid`
    1. Release the ownership of `wlx18a6f71ec0b4` back to the Network Manager