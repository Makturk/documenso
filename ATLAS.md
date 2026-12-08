# Atlas Solo — Documenso kopyası

Upstream: documenso/documenso **v2.20.0**. Değişiklikler (`atlas/v2.20.0-tr` dalı):

1. **Türkçe dil** (`tr`): `packages/lib/constants/locales.ts` + `i18n.ts`;
   `packages/lib/translations/tr/web.po` — imza sayfası, e-imza bilgilendirmesi, imzalı PDF'e eklenen
   imza sertifikası + denetim kaydı ve müşteriye görünen diğer metinler Türkçe (~720 metin);
   kalanlar (Documenso'nun kendi yönetim ekranları) İngilizce (en kopyası). Eksikleri
   `scripts/atlas/untranslated.py` listeler.
2. **`?lang=xx`**: imza bağlantısındaki dil parametresi çereze ve tarayıcı diline üstün gelir
   (`apps/remix/app/root.tsx` + sunucu çizimi `apps/remix/app/entry.server.tsx`). Atlas davet
   e-postası bağlantıya müşterinin dilini ekler. İmza sayfası loader'ının kendi yönlendirmeleri
   (`/complete`, `/rejected`, `/expired`, `/waiting`; `sign.$token+/_index.tsx` + `waiting.tsx`)
   parametreyi taşır (`apps/remix/app/utils/with-lang-param.ts`, yalnız desteklenen diller) —
   yoksa yönlendirmede dil çerezi yazılmadığından zaten imzalanmış bağlantıyı yeniden açan müşteri
   tamamlandı sayfasını İngilizce görüyordu. Gönderenin `redirectUrl`'ine dokunulmaz.
3. **Gönderen firma adı**: belge `externalId` = `atlas-sender:<URI kodlu ad>` ise imza sayfası
   başlığı "<Firma> sizi bu belgeyi imzalamaya davet etti" olur
   (`document-signing-page-view-v1.tsx`). Tüm firmalar tek Documenso ekibinden gönderdiği için.
4. ~~Güvenlik yaması GHSA-3494-9j87-fj64~~ — v2.16.0 dalında geçici `atlas-admin-guard.ts` vardı;
   v2.20.0'a geçişte kaldırıldı, upstream #3351 (`/admin` rotalarında `adminMiddleware`) kapatıyor.
5. Upstream iş akışları kaldırıldı. Bizimkiler:
   - `.github/workflows/atlas-image.yml` — `atlas/**` dalına her push'ta imajı GHCR'ye derler.
   - `.github/workflows/atlas-upstream-check.yml` — ayda bir (her ayın 1'i) upstream'i kontrol eder;
     yeni sürüm ya da bizi etkileyen güvenlik duyurusu varsa `upstream-guncelleme` etiketli issue
     açar (sürüm notu özeti, Atlas commit'lerinin yeni sürüme deneme cherry-pick'i, ortak değişen
     dosyalar, yeni veritabanı göçleri, yeni çevrilecek metinler). Elle: Actions → Run workflow.
     Zamanlanmış iş yalnız **varsayılan daldan** koşar → depo varsayılan dalı güncel atlas dalı olmalı.
6. **İmaj güvenlik sertleştirmesi** (trivy, 2026-11-14): `docker/Dockerfile` taban aşamasında
   `apk upgrade`; runner aşamasından global npm/npx/corepack silinir (`start.sh` göçü
   `node_modules/.bin/prisma` ile çalıştırır). Kök `package.json` `overrides`: `body-parser@1`,
   `follow-redirects`, `systeminformation`, `undici@7`, `@prisma/config → deepmerge-ts ^8`;
   `sharp` 0.35.5; `@prisma/config → effect ^3.22.1` (CVE-2026-121707, 2026-11-30); `nodemailer` ^10 (upstream #3602 ile aynı, `mailchannels.ts` dahil).
   `@documenso/nodemailer-resend` 6.0.1 (2026-11-30; upstream ile aynı, nodemailer 10 + resend 6 ister).
   Upstream bu sürümleri yakalayınca override'lar silinebilir.
7. **Veritabanı imajı** `docker/atlas-postgres/` → `ghcr.io/makturk/documenso:atlas-postgres-<PG_TAG>-<YYYYMMDD>-<kısa sha>` (ilk derleme `…-20261115` sha'sız)
   (iş akışı `atlas-postgres-image.yml`: ilgili yol push'u, her pazartesi, elle). Resmi
   `postgres:15.x-trixie` + `gosu` aynı sürümün kaynağından güncel Go ile (resmi ikili Go 1.24.6 →
   trivy 1 kritik/24 yüksek) + Debian paket yükseltmesi (PostgreSQL paketleri sabit). Ana sürüm
   değişmez; yeni 15.x yamasında iş akışındaki `PG_TAG`'i güncelle. Haftalık derleme canlıya
   kendiliğinden geçmez: yeni tarihli etiketi tara → `pg_dump` → `compose.yml`'de etiketi değiştir →
   `docker compose up -d --no-deps database`. Geri dönüş: aynı `PG_TAG`'in resmi imajı (veri uyumlu).

Lisans: AGPL-3.0 (upstream) — bu depo herkese açık kaynak olarak durur (canlı imajın kaynağı).

## Canlı düzen ve güncelleme
Canlı sunucu düzeni, imaj güncelleme, deneme ve geri dönüş adımları Atlas'ın özel deposunda
(`docs/self-host/documenso-imza.md`). Bu açık depoda sunucu adresi, yol ya da yedek adı tutulmaz.

## Türkçe'yi upstream'e verme
Upstream çevirileri **Crowdin** ile yönetiyor (`crowdin.yml`; kaynak `en/web.po`). Yeni dili
bakımcılar ekliyor; istekler oylamayla öne çıkıyor:
[documenso/documenso#3321](https://github.com/documenso/documenso/issues/3321) (Türkçe yorumu
var; eski istek #3142 bu konuya taşındı). Yol: Türkçe yorumuna 👍 + çevirimizi teklif eden yorum →
Türkçe Crowdin'e eklenince `tr` dosyası Crowdin'e yüklenir. Temiz kopya (İngilizce yer tutucular
boşaltılmış) üret:
```bash
python3 scripts/atlas/export_tr_for_upstream.py /tmp/documenso-tr.po
```
Türkçe upstream'e girerse: `upgrade.sh` sonrası `tr/web.po` çakışmasında upstream'inkini temel al,
bizim müşteri metinlerimizi üstüne koy; uzun vadede yalnız `?lang=` + firma adı + (gerekirse)
yamalar bizde kalır → bakım yükü küçülür.
