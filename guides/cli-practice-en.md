# Three vendors, three free CLI exercises

Cisco IOS · FortiGate · F5 BIG-IP

Explore CLI modes, read device state and save configuration without installing device images. This guide includes commands and checkpoints, so the CLI workflow is useful to study even before you open the site.

Open the links and select EN. These three examples require no account or payment. Use the linked training simulator for the exercises.

Checked as a guest in Turkish and English on 24 December 2026: all 20 tasks across these three labs were completed in each language.

## Cisco IOS: modes and help

Goal: distinguish user, privileged and configuration modes. Watch the prompt change and read the device mode together with the output.

[Open the lab](https://cyberwebeyeos.com/?lang=en#/lab/ios-00)

For help, type show followed by a space and press ?. shw vlan brief is an intentional typo: read the ^ marker, then use the correct command.

```text
enable
configure terminal
interface g0/1
exit
end
show ?
sh ver
conf t
do show ip interface brief
end
shw vlan brief
show vlan brief
```

Checkpoints: The prompt begins as Switch> and becomes Switch# after enable. exit goes up one level; end returns to privileged mode. sh ver shows the version, and do show runs a check from configuration mode.

![Cisco IOS: modes and help](../images/en-ios-00.png)

## FortiGate: config, edit, set, next, end

Goal: learn the FortiOS CLI hierarchy and distinguish a default setting from an uncommitted edit.

[Open the lab](https://cyberwebeyeos.com/?lang=en#/lab/fgt-00)

Type config followed by a space and press ? to explore sections. The abort example discards the unsaved edit in that editing session.

```text
get system status
config ?
config system global
set hostname FGT-A
end
show full-configuration system global
config system global
set admintimeout 30
abort
config firewall address
edit TEST-HOST
set subnet 192.0.2.10/32
next
end
show firewall address
show system global
```

Checkpoints: The hostname should be FGT-A. TEST-HOST should contain 192.0.2.10/32. admintimeout remains at its default of 5; show can omit default values. Select the default-value explanation for the final question.

![FortiGate: config, edit, set, next, end](../images/en-fgt-00.png)

## BIG-IP: bash and tmsh

Goal: read configuration with list, read state with show and save a change persistently.

[Open the lab](https://cyberwebeyeos.com/?lang=en#/lab/f5-01)

The first tmsh command switches from bash into tmsh. For context help, type list net followed by a space and press ?. Answer the two questions in the task panel.

```text
tmsh
show sys version
list net vlan
show net interface
list net ?
modify sys global-settings hostname bigip-lab.lab.example
save sys config
quit
tmsh list sys global-settings hostname
```

Checkpoints: Data interface 1.4 is shown without a link. The hostname should be bigip-lab.lab.example. A change made without save sys config is lost after a restart; choose that answer in the task panel.

![BIG-IP: bash and tmsh](../images/en-f5-01.png)

## What is free, and what requires Premium?

The ios-00, fgt-00 and f5-01 exercises in this guide are free for guests. Other free examples are listed on the Try free page. Free labs are not available for every vendor or learning path. A free account alone does not provide Premium access.

English navigation and translated CLI examples are available. Translation coverage varies by product and lesson; some content, including parts of WAF and DDoS practice, remains in Turkish.

CyberWebEyeOS is an independent training simulator. It does not run the vendor operating system and does not imply vendor endorsement or guarantee certification exam results.

[Complete list of free examples](https://cyberwebeyeos.com/?lang=en#/ucretsiz)

In your next session, reach the same result without copying the commands. Then choose a second lab from the free examples and record which output you used to verify the result.
