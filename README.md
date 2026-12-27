# CyberWebEyeOS Practice Guides

Short, practical guides for Cisco IOS, FortiGate and BIG-IP CLI workflows. Each guide includes commands, checkpoints and links to free browser exercises.

[Türkçe başlangıç](README.tr.md)

## Read or download

- [English guide](guides/cli-practice-en.md) · [PDF](guides/cli-practice-en.pdf)
- [Türkçe rehber](guides/cli-practice-tr.md) · [PDF](guides/cli-practice-tr.pdf)
- [One-page brochure](guides/brochure-en.pdf) · [Tek sayfalık broşür](guides/brochure-tr.pdf)

You can study the commands and checkpoints directly in the guides. To practice in the browser, use the linked free examples: no account or payment is needed for those exercises.

[Watch the silent live demo](demo/cisco-cli-free-demo-en.mp4)

## Free examples

| Exercise | What you practice | Link |
|---|---|---|
| Cisco IOS ios-00 | Modes, help, abbreviations and interpreting command errors | [Open](https://cyberwebeyeos.com/?lang=en#/lab/ios-00) |
| FortiGate fgt-00 | CLI hierarchy, defaults and saving or discarding edits | [Open](https://cyberwebeyeos.com/?lang=en#/lab/fgt-00) |
| BIG-IP f5-01 | bash/tmsh, list/show and persistent save | [Open](https://cyberwebeyeos.com/?lang=en#/lab/f5-01) |

## About the platform

We maintain CyberWebEyeOS, a browser-based network and security practice platform. Selected examples are free; other content requires Premium. The [Try free page](https://cyberwebeyeos.com/?lang=en#/ucretsiz) lists the current scope. A free account alone does not unlock Premium.

The linked exercises use a training simulator rather than a vendor operating system. This project is independent and does not imply vendor endorsement. English navigation and translated CLI examples are available; some other content remains in Turkish.

Checked: 24 December 2026. The three linked labs were completed as guests in Turkish and English, with 20 tasks completed per language. Other vendors, products and lessons are outside that check.

## Product videos (Turkish)

- [Network Simulator: FortiGate ↔ Palo Alto IPsec](demo/network-simulator-ipsec-tr.mp4) — 50.8 seconds.
- [FortiGate GUI: site-to-site IPsec](demo/fortigate-gui-ipsec-tr.mp4) — 34.5 seconds.
- [Packet Detective: DNS evidence](demo/packet-detective-dns-tr.mp4) — 18.6 seconds.

Existing recordings with some sped-up steps. Selected content is free; other content requires Premium. See the site for the current scope.

## Configuration conversion review examples

Two synthetic Cisco-Huawei exercises, input/output files and review findings: https://cyberwebeyeos.com/media-kit/config-conversion/
Files are in examples/config-conversion/.

[English/Türkçe review checklist](examples/config-conversion/review-checklist.en-tr.md): predict the expected fields, compare the synthetic files and record what still needs target-device review.

## Free SYN incident-response exercise

[Open the English exercise](https://cyberwebeyeos.com/?lang=en#/ddos-masasi/vaka-01) · [English walkthrough](https://cyberwebeyeos.com/media-kit/ddos-syn-case/) · [Türkçe rehber](https://cyberwebeyeos.com/media-kit/ddos-syn-case/tr/)

Review network/TCP evidence, choose a defence, compare service health under the same offered load, write a diagnosis and export a report. This introductory standard SYN case is free without an account. It is a synthetic browser model, not a real traffic capture or an appliance benchmark. Only this guided case has been checked end to end in English; other cases have partial translations. The local [summary](examples/ddos-syn-case-summary.json) records the synthetic example.

## What the checks establish

- CLI examples: guest sessions in English and Turkish, checked 24 December 2026; 20 tasks per language across the three linked labs.
- Converter examples: selected fields and same-product parser consistency, checked 25 December 2026; target-device acceptance remains untested.
- Standard guided SYN case: English guest run checked 26 December 2026, including exported report; no claim about every variant or the full catalogue.

These are separate checks with different scopes. A completed training task or a consistent parser result is not production-device validation or evidence of learning outcomes.

## Materials and ownership

This repository contains public educational documents, screenshots, existing demo recordings and synthetic examples. It does not contain the proprietary application source. The maintainers are affiliated with CyberWebEyeOS. See [COPYRIGHT.md](COPYRIGHT.md) for the current rights notice; public availability is not an open-source software licence.
