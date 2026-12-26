# SuperTuxTouch

Linux tabletler ve telefonlar için dokunmatik öncelikli [SuperTuxKart](https://supertuxkart.net/) sürümü (**Flathub’daki** `net.supertuxkart.SuperTuxKart` değildir). Cam görünümlü sanal joystick, drift / eşya / nitro düğmeleri, dokunmatik ayarları ve oyun içi ekran klavyesi içerir. Varsayılanlar, fansız cihazlarda **ısıl** rahatlığı önceleyecek şekilde ayarlanmıştır.

![SuperTuxTouch Surface Pro 9 üzerinde yarış sırasında: solda cam görünümlü direksiyon joysticki, sağda drift, nitro, eşya, geriye bakma ve kurtarma düğmeleri](docs/media/race-surface.jpg)

*Surface Pro 9 üzerinde Cornfield Crossing (Ultramarine Linux, Flatpak, 2880×1920). Ekran üstü kontroller yalnızca dokunmatik donanımda görünür: klavye takıldığında kaybolur, çıkarıldığında bildirimle birlikte geri gelir. Aynı zamanda gerçekte ne kullandığınızı da izler: klavye takılıyken ekrana parmağınızla dokunursanız kontroller geri gelir; tuşlarla sürer veya bir oyun kolu kullanırsanız geri çekilir.*

| | |
|---|---|
| **Ad** | SuperTuxTouch |
| **Flatpak kimliği** | `io.github.dixonSolutions.SuperTuxKartTouch` |
| **Flatpak deposu** | `supertuxtouch` |
| **OpenStore / Click** | `supertuxkarttouch.dixonsolutions` |
| **Android paketi** | `io.github.dixonsolutions.supertuxkarttouch` |
| **Varlıklar** | Kartlar paket içinde; pistler/müzik ilk açılıştaki indirme sihirbazıyla gelir |

## Hızlı kurulum

### Ubuntu Touch (OpenStore)

[![OpenStore](https://open-store.io/badges/en_US.svg)](https://open-store.io/app/supertuxkarttouch.dixonsolutions)

Veya `.click` dosyasını elle yükleyin:

```bash
wget https://dixonSolutions.github.io/SuperTuxKart-Touch/click/latest-arm64.click
pkcon install-local --allow-untrusted latest-arm64.click
```

İlk açılışta oyun içi kurulum penceresi pistleri/kartları (~200 MB) `~/.local/share/supertuxkart-touch/stk-assets/` altına indirir.

### Android (.apk)

[GitHub Releases](https://github.com/dixonSolutions/SuperTuxKart-Touch/releases/latest) sayfasından yükleyin — son on yılın cihazları için `arm64-v8a`, eski telefonlar için `armeabi-v7a`. Kartlar ve pistler APK’nın içinde gelir; ilk açılışta indirme gerekmez.

Yerel derleme: `ANDROID_SDK_ROOT=~/Android/Sdk ./scripts/android-build.sh --arch aarch64` — ayrıntılar için [docs/ANDROID.md](docs/ANDROID.md).

### Linux Flatpak (uzak depo)

```bash
flatpak remote-add --user --if-not-exists --no-gpg-verify supertuxtouch \
  https://dixonSolutions.github.io/SuperTuxKart-Touch/flatpak
flatpak install --user -y supertuxtouch io.github.dixonSolutions.SuperTuxKartTouch
flatpak run io.github.dixonSolutions.SuperTuxKartTouch
```

Yarış verileri eksikse ilk açılışta aynı varlık indirme sihirbazı gösterilir.
İsteğe bağlı: pistleri/kartları yeniden indirmek yerine Flathub’daki `net.supertuxkart.SuperTuxKart` uygulamasının verilerini kullanabilirsiniz (Touch ayrı bir uygulama olarak kalır). Desteklenen yol sihirbazdır; Flathub verilerini paylaşmak yalnızca bir kısayoldur ve o uygulamayı kaldırmak Touch’ı bozmaz.

Çevrimdışı `.flatpak` paketleri (aynı uygulama kimliğiyle) her [GitHub Release](https://github.com/dixonSolutions/SuperTuxKart-Touch/releases/latest) sürümünde bulunur:

```bash
flatpak install --user SuperTuxKartTouch-*-x86_64.flatpak
# veya: SuperTuxKartTouch-*-aarch64.flatpak
```

## Uygulama açılmazsa

```bash
flatpak run io.github.dixonSolutions.SuperTuxKartTouch 2>&1 | tee /tmp/stk-touch.log
# "Couldn't initialise irrlicht" görürseniz: görüntü/GPU oturumu sorunu
```

Uygulamayı `WAYLAND_DISPLAY` / `DISPLAY` olmayan çıplak bir SSH kabuğundan değil, grafik oturumdaki uygulama menüsünden başlatın.
İlk çalıştırmada oyun içi **İndir** adımını tamamlayın (ağ bağlantısı gerekir).

## Eklenti indirme ve SSL

Flatpak, okul/kurumsal ağlarda TLS’i araya sokan sertifikaları tanıyabilmek için Pardus’un sistem CA paketini (`/run/host/etc/ssl/certs/ca-certificates.crt`) kullanır; bulamazsa paket içindeki `cacert.pem` dosyasına düşer. Özel bir CA paketi için:

```bash
flatpak run --env=STK_CA_BUNDLE=/yol/ca-certificates.crt io.github.dixonSolutions.SuperTuxKartTouch
```

Not: `addons.supertuxkart.net` sunucusunun sertifikası yanlış alan adına düzenlenmişse bu yerel bir sorun değildir; sunucu tarafındaki sertifika düzelene kadar tarayıcı ve oyun bu adrese güvenli bağlanamaz.

## Dokunmatik sorunlarını teşhis etme

Ham SDL giriş olaylarını görmek için izleme günlüğünü açabilirsiniz:

```bash
flatpak run --env=STK_TOUCH_DEBUG=1 io.github.dixonSolutions.SuperTuxKartTouch 2>&1 | tee /tmp/stk-touch-input.log
```

Günlükte şu satırlara bakın:

- `[STK_TOUCH] startup ... video=x11|wayland mouse_to_touch=0 ...` — masaüstünde `mouse_to_touch` `0` olmalıdır; gerçek dokunuşlar ayrı `FINGERDOWN/UP/MOTION` satırları üretir.
- `FINGERDOWN touchId=...` — `touchId` gerçek dokunmatik aygıtı gösterir. `touchId=-1` yalnızca SDL bir fare olayından sentetik dokunma ürettiyse görülür; bu tür ikinci bir akış ekran düğmelerini kilitleyebilir.
- `MOUSEBUTTONDOWN ... simulated=0` / `MOUSEMOTION ... simulated=0` — gerçek fare veya dokunmatik yüzey olayları; bunlar ekran düğmelerini ayrı bir fare kanalından çalıştırır.
- `simulated=1` — SDL’nin gerçek dokunuştan ürettiği fare olayıdır; menülerde çalışır ama ekran düğmelerinde ikinci bir dokunmaya dönüşmez.

Pardus ETAP / X11 notu: X11’de her parmak dokunuşu ayrıca fare olayı olarak da üretilir. `SDL_MOUSE_TOUCH_EVENTS` masaüstünde kapalı tutulur; fare desteği oyunun kendi `InputManager` katmanında yalnızca gerçek fare olayları için sağlanır. Böylece parmakla joystick/buton kullanımı ile fareyle tıklama/sürükleme aynı anda çalışabilir.

## Dokunmatik sürüş

Varsayılan olarak sol altta sabit bir **direksiyon** kullanılır: parmağınızı tekerleğin üzerinde sağa/sola kaydırarak dönüş yaparsınız, bırakınca direksiyon merkeze döner. İkinci parmakla aynı anda drift, nitro veya diğer butonlar kullanılabilir. Dokunmatik ayarlarından **Sabit direksiyon** seçeneğini kapatıp eski cam joystick’e geçebilirsiniz.

## Performans

| Profil | Ortam değişkeni | Notlar |
|--------|-----------------|--------|
| **thermal** (varsayılan) | `STK_TOUCH_PERF=thermal` | 30 FPS, RTT 0.55, ışık/gölge kapalı |
| balanced | `STK_TOUCH_PERF=balanced` | 45 FPS, orta kalite |
| quality | `STK_TOUCH_PERF=quality` | 60 FPS, daha zengin grafikler |

```bash
STK_TOUCH_PERF=balanced flatpak run io.github.dixonSolutions.SuperTuxKartTouch
```

## Geliştirici iş akışı

```bash
./scripts/build-engine.sh
./scripts/install-flatpak.sh --from-remote --run
# veya yerel derleyici:
./scripts/install-flatpak.sh --clean
```

GitHub Actions üzerinde yalnızca x86_64 Flatpak derlemek için **Flatpak x86_64** iş akışını (`workflow_dispatch`) `version` girdisiyle çalıştırabilirsiniz; çıkan paket `flatpak-x86_64` artifact’ı olarak yüklenir.

| Yol | Amaç |
|-----|------|
| `engine/` | stk-code çatalı (`TOUCH_STK`, cam HUD) |
| `packaging/start.sh` | Başlatıcı: Flathub varlık keşfi, cam katman, performans |
| `flatpak/` | Manifest, masaüstü girişi, metainfo |
| `click/` | Ubuntu Touch click üst verileri |
| `scripts/android-build.sh` | Motorun kendi Android derlemesini markalar ve yönetir |
| `docs/` | Mimari, sürümler, medya |

## Belgeler

- [docs/ANDROID.md](docs/ANDROID.md) — Android APK: marka kancaları, varlıklar, imzalama
- [docs/RELEASES.md](docs/RELEASES.md) — Flatpak + Click depoları, OpenStore
- [docs/SETUP.md](docs/SETUP.md) — derleme ve tablet üzerinde çalıştırma
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — tasarım kararları

## Lisans

GPL-3 — SuperTuxKart üst projesiyle aynı.
