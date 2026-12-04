# Asan Giriş

Sahibkarların Asan İmza məlumatlarını (nömrə, İD, lazım olsa bankın müştəri kodu) saxlayan və
bir kliklə dövlət saytlarına və internet bankinqlərə giriş formasını dolduran kiçik Windows proqramı.
Telefondakı təsdiq və PIN həmişə əl ilədir; proqram PIN saxlamır.

## İstifadə

- **+** — yeni sahibkar: ad, Asan İmza (bir neçə ola bilər), hansı saytlara girdiyi.
- Siyahıdan sahibkarı seçin → aşağıdakı sayt düyməsini basın (və ya **1–9** rəqəmləri).
- Axtarış: adın bir hissəsini yazın (`eliyev` → `Əliyev`), **Enter**, sonra rəqəm.
- Hər sahibkar **ayrı Chrome pəncərəsində** (ayrı profildə) açılır, kabinetlər qarışmır.
- Eyni Asan İmza ilə ikinci giriş birincinin təsdiqini gözləyir (növbə).
- Sağ klik / iki dəfə klik — düzəltmək, silmək.
- **≡** menyusu: həmişə üstdə, “Daxil ol”u avtomatik bas, şablonları yoxla, yeniləmələr,
  Chrome yolu, ixrac/idxal (başqa kompüterə köçürmək üçün).

Məlumatlar `%LOCALAPPDATA%\AsanGiris\data.bin` faylında Windows-un DPAPI şifrələməsi ilə saxlanır —
yalnız həmin kompüterdə, həmin Windows istifadəçisi oxuya bilər.

## İlk quraşdırma (bir dəfə)

1. GitHub-da **public** repo yaradın (məs. `asan-giris`). Repoda heç bir şəxsi məlumat yoxdur —
   nömrələr yalnız istifadəçilərin kompüterindədir. Public olmalıdır ki, proqram yeniləmələri
   girişsiz yoxlaya bilsin.
2. Bu qovluqdakı bütün faylları repoya yükləyin (`.github` qovluğu da daxil olmaqla).
3. Repoda **Releases → Draft a new release** → tag: `v1.0.0` → **Publish release**.
4. 5–7 dəqiqəyə **Actions** bölməsində yığım bitir və `AsanGiris.exe` həmin buraxılışa əlavə olunur.
5. İstifadəçilər `.exe`-ni Releases səhifəsindən endirir və **yazıla bilən qovluğa** qoyur
   (Masaüstü, Sənədlər — `Program Files` yox, çünki proqram özünü yeniləyir).

> Windows ilk dəfə “Windows protected your PC” deyə bilər (imzasız proqram):
> **More info → Run anyway**.

## Yeniləmələr

**Sayt dəyişdi (xana tapılmır):** repoda `sites.json`-u redaktə edin və yuxarıdakı
`"revision"` rəqəmini 1 artırın. Bütün istifadəçilərdə proqram növbəti açılışda yeni şablonu
özü götürür — yeni `.exe` lazım deyil. Hansı saytın pozulduğunu **≡ → Şablonları yoxla** göstərir.

**Proqramın yeni versiyası:** kodu dəyişib yeni release yaradın (`v1.0.1`, `v1.1.0`…).
İstifadəçinin proqramında “Yeni versiya — yenilə” düyməsi çıxır, bir kliklə yenilənir.

## Şablon formatı (`sites.json`)

Hər sayt: `id`, `name`, `group`, `url`, lazım olsa `frame` (forma iframe içindədirsə) və
`extra` (müştəri kodu kimi əlavə xanalar). `steps` — ardıcıl addımlar:

| `do` | nə edir |
|---|---|
| `click` | düymə/tab basır; `submit: true` — “Daxil ol” düyməsi |
| `fill` | xanaya `value` yazır (`{asan_id}`, `{customer_code}` …) |
| `phone` | nömrəni yazır; `formats` siyahısındakı variantları sınayır və yoxlayır |
| `select` | adi açılan siyahıdan seçir (mygov prefiksi) |
| `choose` | xüsusi açılan siyahıdan seçir (Rabitəbank operatoru) |
| `js` | səhifədə kiçik skript işlədir |

Hədəf: `sel` (CSS), `role`+`name`, `label` və ya `text`. `unless` — bu element artıq görünürsə
addımı keç; `optional` — tapılmasa keç; `watch` — təsdiq gözlənərkən izlənən xana.

Nömrə dəyərləri (`055 333 22 11` üçün): `{phone9}`=553332211, `{prefix}`=55, `{prefix0}`=055,
`{number7}`=3332211.

## Mənbədən işə salmaq (proqramçı üçün)

```
pip install -r requirements.txt
python main.py
```
Playwright-ın öz brauzeri lazım deyil — proqram kompüterdəki Google Chrome-u işlədir.
