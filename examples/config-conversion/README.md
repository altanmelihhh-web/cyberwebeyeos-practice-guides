# Cisco IOS to Huawei VRP: two conversion review exercises

These synthetic examples accompany CyberWebEyeOS Config Converter. They use documentation addresses and contain no customer configuration or credentials.

1. Case 01: VLANs 10/20, access and trunk ports, a VLAN interface and a default route.
2. Case 02: the same configuration with additional security features. The review panel flags Dynamic ARP Inspection and IP Source Guard statements for manual work.

Before opening the target files, use the [English/Türkçe review checklist](review-checklist.en-tr.md) to predict the result and record evidence. It distinguishes the generated trunk command from effective device VLAN membership and asks why unresolved security statements prevent a claim of security equivalence.

Hedef dosyaları açmadan önce [English/Türkçe kontrol listesini](review-checklist.en-tr.md) kullanarak beklenen sonucu ve kanıtları yazın. Üretilen trunk komutuyla cihazdaki etkin VLAN üyeliğini ayrı değerlendirin; çözülmemiş güvenlik ifadeleri varken güvenlik eşdeğerliği varsaymayın.

Open https://cyberwebeyeos.com/?lang=en#/converter and select Cisco IOS as the source and Huawei VRP as the target (VRP V200R series; model unspecified). Paste a source file and convert. Compare the command body with the corresponding Huawei file; the UI adds a target-version header. Inspect the review panel for Case 02: the two untranslated statements are shown there rather than copied into the final target output.

Checked on 25 December 2026 as a guest without an account. Cisco-Huawei conversion is free; other pairs may require Premium. The broader product is proprietary and freemium.

Validation covers the live browser output and consistency with the product's own parsers. Physical-device acceptance remains pending. Review interface names, target model/version and security requirements before applying a configuration. A clean conversion report does not establish production readiness.

Guide: https://cyberwebeyeos.com/media-kit/config-conversion/
Product: https://cyberwebeyeos.com/en/config-converter/
