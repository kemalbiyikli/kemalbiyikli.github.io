---
title: vCenter HA Ortamında VAMI ile Update Nasıl Yapılır?
date: 2026-12-22T17:00:00
draft: false
tags:
  - VMware
  - vCenter
  - Upgrade
slug: vcenter-ha-vami-update
---
vCenter HA yapılandırılmış bir ortamda VAMI üzerinden doğrudan patch uygulanamamaktadır. Patch öncesinde HA'yı kaldırıp, patch'i uygulayıp ardından HA'yı yeniden kurmak gerekmektedir. Bu yazıda 8.0.3.00000'dan 8.0.3.01200'e geçiş örneğiyle adımları anlatıyorum.

HA kaldırılmadan önce yapılan update **precheck** işleminde aşağıdaki gibi uyarı vermektedir.

![Ön kontrol hatası](/images/vcenter-ha-vami-update/vcenter-ha-vami-update-1.png)

## 1. Mevcut yapılandırmayı not edin.

vCenter nesnesinde **Configure &gt; vCenter HA** altında durumun sağlıklı olduğunu kontrol edilir.

![vCenter HA durumu](/images/vcenter-ha-vami-update/vcenter-ha-vami-update-2.png)

HA'yı tekrar kurarken gerekecek bilgileri kaydedilir

- Üç node'un vCenter HA IP adresleri ve subnet bilgisi
- vCenter HA port group'u
- Passive ve Witness VM'lerinin host ve datastore yerleşimi

## 2. vCenter HA'yı kaldırın

**Remove vCenter HA** butonuna basın ve **Delete Passive and Witness node VMs** seçeneğini işaretleyin.

![Remove vCenter HA](/images/vcenter-ha-vami-update/vcenter-ha-vami-update-3.png)

Active node'daki HA için önceden oluşturulmuş olan ikinci ağ kartı silinmez. Update sonrasında bu interface HA yapılandırmasında tekrar kullanılacaktır.

Remove vCenter HA işlemi bitince sayfada **Set Up vCenter HA** butonu görünür.

![vCenter HA kaldırıldı](/images/vcenter-ha-vami-update/vcenter-ha-vami-update-4.png)

## 3. Staging ve Snapshot

- Update öncesinde VAMI üzerinden **stage** işlemini başlatın.
- Stage tamamlandığında vCenter VM'inin Memory’siz snapshot'ını alın.

## 4. Patch'i uygulayın

VAMI &gt; **Update** altında sürümü seçip **Stage and Install** deyin. HA kaldırıldığı için ön kontrol hatası artık çıkmaz, geriye aşağıdaki uyarılar kalır. **Lifecycle Manager** ile bir bağlayıcı durumunuz yoksa ve **Backup** da aldıysanız bu uyarıları dikkate almanıza gerek yok. Log partition uyarısı için de ne yapılması gerektiğine [vCenter 8.0 U3h Güncellemesi ve 50 GB Log Diski Uyarısı](/vcenter-log-diski-50gb/) yazısından ulaşabilirsiniz.

![Ön kontrol uyarıları](/images/vcenter-ha-vami-update/vcenter-ha-vami-update-5.png)

Uyarıları değerlendirdikten sonra **Ignore and Continue** ile devam edip güncellemeyi tamamlayın.

## 5. HA'nın yeniden kurulması

1. Update’in başarılı bir şekilde gerçekleştiğini kontrol ediyoruz.
2. Her şey sağlıklı ise snapshot'ı siliyoruz.
3. **Set Up vCenter HA** ile HA'yı not aldığımız bilgilerle yeniden kuruyoruz.