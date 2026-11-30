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

## Canlı düzen (166.1.94.181, `/opt/documenso/`)
- `compose.yml`: proje `documenso-production`; servisler `database` (postgres:15, kendi birimi) +
  `documenso` (imaj satırının yanında yorum olarak geri dönüş imajı). Traefik (`dokploy-network`)
  `imza.atlassolo.com` → konteyner 3000. Aynı kutuda başka servisler var (reBildir, asistan,
  Supabase) → **yalnız `documenso` servisine dokun**, her zaman `--no-deps`.
- `.env`: Documenso ayarları. `NEXT_PUBLIC_DISABLE_SIGNUP=true` — hesap açma kapalı; imza
  tamamlandı sayfasındaki "hesap aç" paneli görünmez (yedek: `.env.bak-2026-10-16-pre-disable-signup`).
- Canlı (2026-11-30, v2.20.0, varsayılan dal `4eaf899` = #7 nodemailer-resend 6.0.1 + #8 effect 3.22): `ghcr.io/makturk/documenso:atlas-4eaf89906025`
  (göç yok → geri dönüş doğrudan `atlas-3152607d001c`; yedek `compose.yml.bak-imgupd-2026-11-30-pre-4eaf899`; trivy 0/0;
  uçtan uca imza denemesi geçti: Türkçe imza sayfası + firma adı → COMPLETED, imzalı PDF /ByteRange, BackgroundJob'lar COMPLETED).
- Önceki canlı (2026-11-15, v2.20.0, varsayılan dal `3152607` = #4 + #5): `ghcr.io/makturk/documenso:atlas-3152607d001c`
  (madde 6; göç yok → geri dönüş doğrudan `atlas-4790c293c596`, daha önce `atlas-e7e87154b6f3`;
  yedek `compose.yml.bak-imgupd-2026-11-15-pre-3152607`).
  DB `ghcr.io/makturk/documenso:atlas-postgres-15.20-trixie-20261115-3152607` (madde 7; yedek
  `/opt/atlas/backup/tools/documenso-db-2026-11-15-pre-3152607.dump`; geri dönüş `postgres:15.20-trixie`, veri uyumlu).
  Ara adımlar: DB `postgres:15.19-trixie` → `postgres:15.20-trixie` (yedek `…/documenso-db-2026-11-14-pre-pg15.20.dump`,
  `compose.yml.bak-imgupd-2026-11-14`) → `atlas-postgres-15.20-trixie-20261115` (`…-2026-11-15-pre-atlas-postgres.dump`,
  `compose.yml.bak-imgupd-2026-11-15`). trivy (düzeltmesi olan kritik/yüksek): iki imaj da 0. Kutu: 144.76.18.83.
- Uçtan uca canlı test (2026-11-15, her imaj değişiminden sonra, 3 kez): Atlas'ın ortak Documenso hesabıyla belge
  (dil tr, `atlas-sender:` firma adı, `distributionMethod: NONE`) → `/sign/<token>?lang=tr` Türkçe + firma adı →
  imza → COMPLETED, mühürlü PDF dijital imzası geçerli, sertifika Türkçe, 6 webhook 200 → test belgesi silindi.
  Ayrıca girişsiz `/admin/users.data` → `/signin` (veri yok), SMTP `verify()` + gerçek gönderim (nodemailer 10).
- Önceki canlı (2026-10-16, v2.20.0): `ghcr.io/makturk/documenso:atlas-e7e87154b6f3` (`?lang` yönlendirmede
  korunur; göç yok → geri dönüş doğrudan `atlas-f7139de41f00`, yedek `compose.yml.bak-2026-10-16-pre-lang-redirect`).
  v2.20.0'a ilk geçiş `atlas-f7139de41f00` ile — 2 göç uygulandı. Önceki: `atlas-b85c01246f17` (v2.16.0; yalnız göç öncesi yedekle geri dönülür:
  `/root/documenso-2026-10-16-pre-v2.20.0.dump`, `compose.yml.bak-2026-10-16-pre-v2.20.0`).
- İlk Atlas öncesi imaj (v2.16.0, 2026-07-21 derlemesi):
  `documenso/documenso@sha256:945bd2c04306bd5d78def0c4ceafdffb6b0a106cd6a2543db5acda9a6424b2d9`

## Upstream güncelleme (aylık issue geldiğinde)

Önce issue'yu oku: **güvenlik duyurusu** varsa bekletme; yoksa birkaç sürümü toplu taşımak da olur.
"Yeni veritabanı göçü" sayısı > 0 ise geri dönüş yedekten yapılır (adım 5).

**1. Upstream'i birleştir** (yerel kopya `~/Projects/atlas-documenso`):
```bash
git checkout atlas/v2.16.0-tr && git pull
scripts/atlas/upgrade.sh v2.21.0
```
Betik `atlas/v2.21.0-tr` dalını upstream etiketinden açar, Atlas commit'lerini üstüne taşır (bizim
sildiğimiz upstream iş akışlarındaki çakışmaları kendisi çözer), `ATLAS_BASE_TAG` ve imaj etiketini
günceller, çeviri kataloğunu yeniden çıkarır ve eksik müşteri metinlerini listeler. Gerçek çakışmada
durur: çöz → `git cherry-pick --continue` → kalan commit'leri elle `git cherry-pick`.
Issue'daki "ortak değişen dosyalar"a (bugün `root.tsx`, `entry.server.tsx`,
`document-signing-page-view-v1.tsx`) özellikle bak: `?lang=` ve firma adı hâlâ çalışıyor mu.

**2. Çevir**: `python3 scripts/atlas/untranslated.py` → listelenenleri
`packages/lib/translations/tr/web.po`'da çevir (yer tutucular `{x}`, `<0>…</0>` aynen kalır), tekrar
çalıştır → `0 çevrilmemiş`. ATLAS.md'nin ilk satırındaki sürümü güncelle. Commit.

**3. İmajı derle**: `git push -u origin atlas/v2.21.0-tr` → Actions `atlas-image` (~30–40 dk) →
`ghcr.io/makturk/documenso:atlas-<12 haneli sha>`. Canlıda her zaman bu **değişmez** sha etiketini kullan.

**4. Deneme konteynerinde doğrula** (canlıya dokunmadan, 166'da):
```bash
cd /opt/documenso
IMG=ghcr.io/makturk/documenso:atlas-<sha>
docker pull $IMG
```
- **Göç YOKSA**: canlı veritabanını kullanabilir (şema değişmez):
  ```bash
  docker run -d --name documenso-deneme --env-file .env --network documenso-production_default \
    -v /opt/documenso/cert.p12:/opt/documenso/cert.p12:ro -p 127.0.0.1:3901:3000 $IMG
  ```
- **Göç VARSA**: deneme konteyneri açılışta göçleri çalıştırır → canlı veritabanına BAĞLAMA.
  Yedekten geçici bir veritabanı kur ve onu kullan:
  ```bash
  docker exec documenso-production-database-1 sh -c 'pg_dump -U "$POSTGRES_USER" -Fc "$POSTGRES_DB"' > /root/documenso-deneme.dump
  docker run -d --name documenso-deneme-db --network documenso-production_default \
    -e POSTGRES_USER=deneme -e POSTGRES_PASSWORD=deneme -e POSTGRES_DB=deneme postgres:15
  docker exec -i documenso-deneme-db pg_restore -U deneme -d deneme --no-owner < /root/documenso-deneme.dump
  # .env'in kopyasında DATABASE_URL / DIRECT_URL'i documenso-deneme-db'ye çevir → --env-file .env.deneme
  ```
  (`.env` değerlerini ekrana/sohbete basma. `.env` kabukla `source` edilemez (boşluklu değer var);
  veritabanı kullanıcı/adı yukarıdaki gibi konteynerin kendi ortamından okunur.)
- Bilgisayardan: `ssh -L 3901:127.0.0.1:3901 root@166.1.94.181` → `http://localhost:3901`.
  Kontrol: gerçek bir imza bağlantısının yolu `/sign/<token>?lang=tr` (yalnız açıp bak, imzalama) →
  Türkçe + başlıkta firma adı; `curl -s -o /dev/null -w '%{http_code}' 'http://localhost:3901/admin/users.data?_routes=routes%2F_authenticated%2B%2Fadmin%2B%2Fusers._index'`
  → 302 ya da 202 + gövde `["SingleFetchRedirect",…,"/signin","status",302,…]` (v2.20.0 böyle döner;
  girişsiz yönetici verisi yok — gövdede e-posta adresi olmamalı); konteyner günlüğünde hata yok (`docker logs documenso-deneme`).
- `.env.deneme`'de e-postayı da kapat (`NEXT_PRIVATE_SMTP_HOST=127.0.0.1`, `NEXT_PRIVATE_SMTP_PORT=1`) ve
  `NEXT_PUBLIC_WEBAPP_URL`/`NEXT_PRIVATE_INTERNAL_WEBAPP_URL`'i `http://localhost:3901` yap; kopya DB'de
  webhook'u kapat (`update "Webhook" set enabled=false`) — yoksa deneme gerçek müşteriye hatırlatma, Atlas'a olay
  gönderebilir. İmza sayfasını görmek için kopyada bir alıcıyı `NOT_SIGNED` + belgeyi `PENDING` yapabilirsin.
- Yerelde `npm ci` Playwright tarayıcı indirmesinde takılırsa: `PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1 npm ci`.
- Bitince: `docker rm -f documenso-deneme documenso-deneme-db; rm -f /root/documenso-deneme.dump .env.deneme`

**5. Canlıya al**:
```bash
cd /opt/documenso
docker exec documenso-production-database-1 sh -c 'pg_dump -U "$POSTGRES_USER" -Fc "$POSTGRES_DB"' > /root/documenso-$(date +%F).dump   # göç varsa ŞART
cp compose.yml compose.yml.bak-$(date +%F)
# compose.yml → documenso.image: yeni sha etiketi; yorumdaki "geri dönüş" = bir önceki çalışan imaj
docker compose up -d --no-deps documenso
docker logs -f --since 2m documenso-production-documenso-1   # "Server listening"; hata yok
```
Sonra `https://imza.atlassolo.com` + yukarıdaki iki kontrol (Türkçe imza sayfası, `/admin` probu 302).
Atlas'tan (demo kiracı) test adresine bir belge gönderip imzala → imzalı PDF + sertifika Türkçe mi.

**6. Geri dönüş**:
- Göç YOKSA: `compose.yml` imaj satırını yorumdaki önceki imaja çevir → `docker compose up -d --no-deps documenso`.
- Göç VARSA: eski imaj yeni şemayla çalışmayabilir → önce `docker compose stop documenso`, yedeği geri yükle
  (`docker exec -i documenso-production-database-1 sh -c 'pg_restore -U "$POSTGRES_USER" -d "$POSTGRES_DB" --clean --if-exists' < /root/documenso-<tarih>.dump`),
  sonra eski imaj + `up -d --no-deps documenso`. Yedekten sonra imzalanan belgeler kaybolur → hızlı karar ver.

**7. Kapat**:
```bash
gh repo edit Makturk/documenso --default-branch atlas/v2.21.0-tr   # aylık kontrol yeni daldan koşsun
```
Issue'yu kapat (hangi sha canlıda, göç vardı mı). Atlas tarafında `src/lib/esign/documenso.ts`
yorumundaki sürüm notunu güncelle.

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
