# bsat-kulup-sunucu

Ad Soyad: Elif Barca İlişen
Port: 8065

## Adımlar

**Adım 0:** GitHub hesabımda `bsat-kulup-sunucu` adlı public bir depo oluşturdum. Ubuntu'da bir SSH anahtarı üretip GitHub'a tanıttım, depoyu ev dizinime klonladım ve kanıtlar için `kanitlar` klasörünü açtım.

**Adım 1:** Belleği `free -h`, kök dizinin diskini `df -h /`, işlemci sayısını `nproc`, ağ arayüzlerini ve IP adresini `ip -br addr` ile inceledim. Dört çıktıyı sırasıyla `1-makine.txt` dosyasında topladım.

**Adım 2:** `groupadd` ile `kulup` grubunu açıp `usermod -aG` ile kullanıcımı gruba ekledim. `/srv/kulup` klasörünü oluşturdum, `chown` ile sahibini ve grubunu, `chmod 775` ile izinlerini ayarladım.

**Adım 3:** `apt` ile Nginx'i kurdum. Ayar dosyasında portu 8065 yaptım ve sayfa klasörünü `/srv/kulup` olarak değiştirdim; `nginx -t` denetiminden sonra `systemctl` ile servisi yeniden başlatıp açılışa ekledim.

**Adım 4:** `duyurular.txt` dosyasına kulüp duyurularını yazdım ve `duyuru.sh` betiğinde satır sayısını ve zamanı alan iki satırı tamamladım. Betiği `chmod +x` ile çalıştırılabilir yapıp elle denedim, sonra `crontab` ile beş dakikada bir çalışmasını sağladım ve eklediğim yeni duyurunun cron sayesinde sayfaya geldiğini gördüm.

**Adım 5:** `ss -tln` çıktısını süzerek 8065 portunun dinlendiğini doğruladım. `curl -I` ile yalnızca yanıt başlıklarını aldım ve ilk satırda `200 OK` gördüm; sayfayı tarayıcıda da açtım.

**Adım 6:** Nginx servisinin systemd kayıtlarını `journalctl -u nginx` ile, sunucuya gelen istekleri ise `access.log` dosyasının son satırlarıyla inceledim. Günlükte isteğin hangi adresten, ne zaman, hangi sayfaya geldiğini ve yanıt kodunu okudum.

**Adım 7:** Ev dizinimde `yedek` klasörü açıp `/srv/kulup` klasörünü `tar` ile tarihli bir `.tar.gz` arşivine yedekledim. Arşivi açmadan içeriğini `tar -tzf` ile listeledim.

## Yapay zekâ kullanımı

Bu ödevde Claude (Anthropic) yapay zekâ aracından yardım aldım: ödev adımlarını anlamak, WSL kurulumu, komutların ne işe yaradığını öğrenmek için. Bütün komutları kendi Ubuntu terminalimde çalıştırıp çıktıları kendim kontrol ettim. `duyuru.sh` içindeki iki "TAMAMLAYIN" satırını yapay zekadan yardım alarak yaptım. Hata aldığım yerlerde yapay zeka ile hatanın nedeni ve çözümlerinde beraber çalışıldı. Readme'deki adımlarda neler yaptığımı kendim yazdım. Yazdıklarımın anlatım bozukluğu giderilmesi için yapay zekadan destek aldım.
