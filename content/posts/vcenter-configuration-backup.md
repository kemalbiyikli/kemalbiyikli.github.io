---
title: One Shot! | vCenter Configuration Backup
date: 2026-12-28T15:00:00
draft: false
tags:
  - VMware
  - vCenter
  - Backup
slug: vcenter-configuration-backup
---
Normal şartlarda VMware, vCenter backup'ının VAMI üzerinden bir SFTP sunucuya alınmasını önermektedir. Ancak birçok ortamda daha pratik ve hızlı olması nedeniyle VM image backup tercih edilmektedir ve çoğu senaryoda da bu yapı iş görmektedir. Fakat vCenter'da gerçek bir backup'tan söz etmek istiyorsak VAMI üzerinden alınan backup en güvenilir yöntemdir.

Bu yazıda VAMI üzerinden tek seferlik, basit bir backup almayı anlatacağım. Bu yöntemi düzenli backup için önermiyorum; bir SFTP sunucusu kurup backup'ları oraya gönderecek şekilde planlamak en sağlıklısı olacaktır.

Anlık bir ihtiyaç için SFTP sunucu deploy etmek zaman alacağından, kendi kullandığım pratik bir yöntemi paylaşacağım.

Burada imdadımıza **Rebex Tiny SFTP Server** yetişiyor. Portable olarak sunulan bu yazılımla kendi bilgisayarımızı bir SFTP sunucusu olarak kullanabiliyoruz. Uygulamayı açıp Start butonuna bastığınızda SFTP server kullanılabilir duruma gelmektedir.

Uygulama varsayılan dizin olarak `/data` dizinini kullanmaktadır. Varsayılan kullanıcı adı `tester`, parola ise `password` olarak gelmektedir. Tek seferlik bir işlem için kullanacağımdan burada bir değişiklik yapmıyorum.

![Rebex Tiny SFTP Server](/images/vcenter-configuration-backup/vcenter-configuration-backup-1.png)

SFTP sunucusunu ayağa kaldırdıktan sonra vCenter'a VAMI arayüzünden bağlanıp Backup sekmesine geliyoruz. Bu ekranda **Backup Now** seçeneğini seçiyoruz. Configure butonu takvime bağlayacağımız işlemler için kullanılan bölümdür; tek seferlik backup alacağımız için buraya dokunmuyoruz. Açılan pencerede SFTP bilgilerini girdikten sonra backup'ını almak istediğimiz komponentleri işaretliyoruz ve Start butonuna bastığımızda backup işlemi başlıyor.

Backup location: `sftp://192.168.120.11:22/data`

User: `tester`

Password: `password`

![Backup Now penceresi](/images/vcenter-configuration-backup/vcenter-configuration-backup-2.png)

![Backup devam ediyor](/images/vcenter-configuration-backup/vcenter-configuration-backup-3.png)

Backup tamamlandıktan sonra, vCenter installer'daki Restore seçeneğiyle yeni bir appliance deploy ederek geri dönebileceğimiz bir backup'ımız oluyor. Geri dönüşte encryption parolası gerekeceği için onu saklamayı unutmayın.

![Backup tamamlandı](/images/vcenter-configuration-backup/vcenter-configuration-backup-4.png)