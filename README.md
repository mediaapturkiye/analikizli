# Analı Kızlı — müşteri takip uygulaması

Adres: **https://crm.mediaapturkiye.com**

## Nerede ne var

| Parça | Nerede | Ne işe yarar |
|---|---|---|
| Uygulama kodu | GitHub → `mediaapturkiye/analikizli` (bu depo) | GitHub Pages ile yayınlanır. Depoya yapılan her değişiklik yaklaşık 1 dakikada siteye yansır. |
| Kayıtlar ve girişler | Firebase projesi **analikizli** (Google hesabı) | Firestore = tüm kayıtlar. Authentication = kullanıcılar ve şifreler. |
| Alan adı | Wix → mediaapturkiye.com → DNS | CNAME kaydı: `crm` → `mediaapturkiye.github.io` |

Uygulama Claude'a bağlı değildir. Claude kapansa da, bu sohbet silinse de uygulama ve kayıtlar çalışmaya devam eder.

## Sık yapılan işler

**Revizyon / yeni özellik**
Claude'da yeni bir sohbet aç (GitHub bağlı olsun) ve şöyle yaz:
"mediaapturkiye/analikizli deposundaki Analı Kızlı uygulamasında şunu değiştir: …"
Claude kodu günceller ve depoya gönderir, site kendiliğinden güncellenir. Bilgisayara bağlı yeni bir sohbet de olur, kod GitHub'da durduğu için hiçbir şey kaybolmaz.

**Yeni kullanıcı ekleme**
1. Firebase → Authentication → Users → Kullanıcı ekle (e-posta + şifre).
2. Firebase → Firestore Database → Kurallar (Rules) → e-posta listesine yeni adresi ekle → Yayınla (Publish).

**Şifre unutuldu**
Uygulamada "Şifremi unuttum" ya da Firebase → Authentication → kullanıcı → şifre sıfırlama.

**Yedek alma**
Uygulamada **+ → Ayarlar → Tüm kayıtları yedekle** (yalnızca uygulama sahibi görür). İnen dosya aynı yerdeki **içe aktar** ile geri yüklenebilir. Ayda bir yedek almak iyi olur.

## Sorun çıkarsa

- **Site açılmıyor:** GitHub → bu depo → Settings → Pages. "Custom domain" alanında `crm.mediaapturkiye.com` yazmalı ve DNS kontrolü başarılı görünmeli. Değilse Wix'teki CNAME kaydını kontrol et.
- **"Bu hesabın erişimi yok":** O e-posta Firestore kurallarındaki listede yok. Yukarıdaki "Yeni kullanıcı ekleme" 2. adım.
- **"E-posta ya da şifre hatalı":** Firebase → Authentication'da kullanıcı var mı, e-posta doğru mu kontrol et.
- **Kayıtlar gelmiyor:** İnternet bağlantısı; Firebase konsolunda Firestore'un açık olduğu; ücretsiz kotanın aşılmadığı (Usage sekmesi).

## Dosyalar

- `index.html` — uygulamanın tamamı
- `manifest.webmanifest`, `icon-*.png` — ana ekran ikonu
- `CNAME` — alan adı
- `firestore.rules.txt` — Firestore kurallarının şablonu (e-postalar yer tutucu)

## Gizlilik

Bu depo herkese açıktır ama içinde müşteri bilgisi, e-posta adresi ya da şifre yoktur. Firebase yapılandırma anahtarı gizli bir bilgi değildir; kayıtlara kimin erişeceğini Firestore kuralları belirler.
