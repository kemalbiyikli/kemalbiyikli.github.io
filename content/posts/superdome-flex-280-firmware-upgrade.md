---
title: Superdome Flex 280 Firmware ve I/O Service Pack Upgrade Süreci
date: 2026-12-28T15:56:00
draft: true
tags:
  - HPE
  - Superdome Flex
  - Firmware
  - Upgrade
slug: superdome-flex-280-firmware-upgrade
---
Fiziksel sunucuların BIOS ve yönetim katmanında tespit edilen güvenlik zafiyetlerinin ve hataların giderilmesi, ayrıca yeni işletim sistemleriyle uyumluluğun artırılması amacıyla üreticiler düzenli olarak yeni firmware sürümleri yayınlamaktadır. Altyapının sağlığını ve sürekliliğini sağlamak için bu geliştirmelerin takip edilmesi ve uygun şekilde uygulanması gerekir.

Superdome Flex 280 sunucularda firmware upgrade işleminin birden fazla yöntemi vardır. Kullandığım ve test ettiğim yöntemi aşağıda adım adım paylaşıyorum.

## 1. Hazırlık

Superdome Flex 280 sunucularda firmware ile birlikte I/O Service Pack'in de upgrade edilmesi gerekmektedir. Kullanılacak firmware sürümü ile I/O Service Pack'in birbiriyle uyumlu olması önemlidir.

Uyumluluğu üreticinin [dokümanından](https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=a00108814en_us) kontrol ettikten sonra kullanacağımız [Firmware](https://support.hpe.com/connect/s/softwaredetails?language=en_US&collectionId=MTX-fb96dbe97ccd4704&tab=releaseNotes&softwareId=MTX_e9302c5cee6f4457b2bbf8a370) ve [I/O Service Pack](https://support.hpe.com/connect/s/softwaredetails?language=en_US&collectionId=MTX-fb96dbe97ccd4704&tab=releaseNotes&softwareId=MTX_e9302c5cee6f4457b2bbf8a370) dosyalarını indiriyoruz.

Upgrade işlemini RMC komut satırı üzerinden, SFTP kullanarak gerçekleştireceğiz. RMC ile haberleşen mevcut bir SFTP sunucunuz varsa firmware dosyasını yüklemek için onu kullanabilirsiniz. Ben bu işlem için [Rebex Tiny SFTP](https://www.rebex.net/tiny-sftp-server/) uygulamasını tercih ettim.

## 2. SFTP'nin Hazırlanması

1. İndirdiğiniz Rebex Tiny SFTP Server arşivini bir klasöre çıkarın.
2. `RebexTinySftpServer-Binaries-Latest\data` dizinine gidin. Güncellemede kullanılacak firmware dosyasını (`sd-flex280-2.10.04-fw.tars`) doğrudan `data` klasörünün içine kopyalayın.
3. `RebexTinySftpServer.exe` uygulamasını çalıştırarak SFTP servisini başlatın.

> **Not:** Rebex Tiny SFTP varsayılan olarak `tester` kullanıcısı, `password` parolası ve 22 portu ile hizmet verir. Root dizini olarak doğrudan `data` klasörünü gösterir. Bu ayarlara dokunmadan devam edebilirsiniz. Varsayılan parola herkesçe bilindiği için işlem bitince servisi kapatın.

## 3. Firmware Upgrade İşlemi

Upgrade işlemine başlamadan önce sunucuda nPar'ın offline durumda olması gerekir. Bunun için sunucu üzerindeki yükleri cluster'daki diğer sunuculara dağıtın ve işletim sistemini kontrollü şekilde kapatın.

nPar'ın tamamen offline duruma geçtiğinden emin olduktan sonra RMC'ye SSH ile bağlanın ve SFTP'ye aktardığınız firmware dosyasını göstererek aşağıdaki komutu çalıştırın:

```
update firmware url=sftp://tester@<SFTP_SUNUCU_IP>/sd-flex280-2.10.04-fw.tars
```

Komutu çalıştırdıktan sonra dosyanın RMC'ye aktarımı başlar. Ardından sistem doğrulama yaparak upgrade'e uygun olup olmadığını kontrol eder. İşlem uygunsa devam etmek isteyip istemediğinizi sorar. `yes` yazarak devam edin ve upgrade işleminin tamamlanmasını bekleyin.

## 4. I/O Service Pack Kurulumu

Firmware upgrade tamamlandıktan sonra sunucuyu reboot edin. Eş zamanlı olarak tarayıcıdan RMC'ye bağlanıp sunucunun Remote Console'unu açın.

Remote Console üzerinden I/O Service Pack ISO dosyasını bağlayın ve bu ISO üzerinden boot edin. Bu ekranda güncellenecek sistem komponentlerini manuel seçebilir veya Automatic mode ile ilerleyebilirsiniz.

Service Pack upgrade işlemi tamamlandığında sistem otomatik olarak reboot eder.

Sunucu açıldıktan sonra RMC'ye SSH ile bağlanıp aşağıdaki komutla firmware versiyonunu kontrol edin:

```
show firmware
```
