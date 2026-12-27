# Converter review checkpoint / Dönüştürücü kontrol noktası

## English

Use the two synthetic cases as review exercises. Before opening the supplied Huawei output, write down these expectations from the Cisco source:

1. Which VLANs exist, which access VLAN DESK-A uses, and which native VLAN UPLINK uses.
2. Which VLANs UPLINK should permit; distinguish the explicitly generated command from the effective allowed VLAN set on a particular device.
3. The VLAN interface address and default-route next hop.
4. For Case 02, which source security statements appear in the review panel instead of the target file, and why the target configuration is not security-equivalent until those items are resolved.

Compare the expected values with the corresponding checks JSON and Huawei text. Record evidence for each result, not just “conversion succeeded”. A matching text check establishes only consistency of the example. The effective trunk membership can depend on the model/version, defaults and existing configuration. Confirm those separately before device use; do not assume that an allow-pass command replaces every pre-existing VLAN membership.

Both cases use documentation addresses. No real device or customer configuration is required for this review. Target-device acceptance remains untested.

## Türkçe

İki sentetik vakayı inceleme alıştırması olarak kullanın. Verilen Huawei çıktısını açmadan önce Cisco kaynağından şu beklentileri yazın:

1. Oluşturulan VLAN'lar, DESK-A erişim VLAN'ı ve UPLINK native VLAN'ı.
2. UPLINK üzerinde izin verilmesi gereken VLAN'lar; üretilen açık komutla belirli bir cihazdaki etkin izin kümesini ayırın.
3. VLAN arayüz adresi ve varsayılan rotanın sonraki atlaması.
4. Vaka 02'de hedef dosyaya aktarılmayıp inceleme panelinde gösterilen güvenlik ifadeleri ve bunlar çözülmeden neden güvenlik eşdeğerliği kurulamayacağı.

Beklentileri ilgili checks JSON ve Huawei metniyle karşılaştırın. Yalnız “dönüşüm başarılı” demek yerine her sonuç için kanıt yazın. Metin kontrolünün eşleşmesi yalnız örneğin tutarlılığını gösterir. Etkin trunk üyeliği model/sürüm, varsayılanlar ve mevcut yapılandırmaya bağlı olabilir. Cihaz kullanımı öncesinde bunları ayrıca doğrulayın; allow-pass komutunun mevcut tüm VLAN üyeliğini değiştirdiğini varsaymayın.

Her iki vaka dokümantasyon adresleri kullanır. İnceleme için gerçek cihaz veya müşteri yapılandırması gerekmez. Hedef cihaz kabulü henüz sınanmadı.
