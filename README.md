# Pul Dəftəri

Gəlir və xərcləri yazmaq üçün telefon proqramı (PWA). Aylıq icmal, gündəlik orta xərc,
"bu gün nə qədər xərcləyə bilərəm", yığım planı, hədəf və məsləhətlər.

Qeydlər əvvəlcə telefonun özündə saxlanır. İstəsən, Firebase ilə telefon və kompüter arasında sinxron olur.

## GitHub Pages-ə yükləmək

1. github.com-da yeni repo yarat, adı məsələn `pul-defteri` (Public).
2. **Add file → Upload files** ilə bu qovluqdakı faylları at:
   `index.html`, `manifest.json`, `sw.js`, `icon-180.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `README.md`
   (`.claude` qovluğu lazım deyil).
3. **Settings → Pages → Branch: main, / (root) → Save**.
4. Bir-iki dəqiqədən sonra ünvan açılır: `https://<istifadəçi-adın>.github.io/pul-defteri/`

## Telefona quraşdırmaq

- **Android (Chrome):** ünvanı aç → ⋮ → **Proqramı quraşdır** / **Ana ekrana əlavə et**.
- **iPhone (Safari):** ünvanı aç → Paylaş → **Ana ekrana əlavə et**.

## Telefon ↔ kompüter sinxronu (istəyə görə)

Proqramda **Yığım → Sinxron** bölməsinə Firebase Realtime Database ünvanını və açarı yaz.
Qaib Jurnalının bazasını işlətmək olar: məlumat `/vaults/<açar>/pul` altına yazılır, Qaib-in məlumatına toxunmur.
"Yeni açar yarat" ilə ayrıca açar yaratmaq daha təhlükəsizdir. Hər cihazda **eyni ünvan və eyni açar** yaz.

## Yeniləmə

`index.html` dəyişəndə GitHub-a yenidən yüklə. Proqram növbəti açılışda yeni versiyanı götürür.
Əgər `sw.js` də dəyişirsə, içindəki `CACHE` adını dəyiş (məsələn `pul-20261128-2`).
