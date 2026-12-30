# Стандарт создания и передачи сайта (Clubika)

Версия 2026-12-30. Используется для новых проектов, не только гостиниц. Один объект — один паспорт данных и одна согласованная поставка. Это инструкция и проверенный архитектурный подход, а не готовый универсальный CMS-пакет или обещание всех интеграций.

## 1. От задачи к готовому продукту

1. **Исследование.** Определить настоящего владельца, существующий сайт/карточки, целевую аудиторию, язык, услуги, путь клиента (от поиска до действия), что уже хорошо работает. Зафиксировать точку А, точку Б и один измеримый результат. Не переделывать рабочий процесс только ради дизайна.
2. **ТЗ и источники.** Согласовать объем: информационный сайт, заявки, прямое бронирование, интеграции, редактор, платежи. Для каждого поля указать подтвержденный источник и кто вправе его редактировать. Не придумывать цены, наличие, телефоны, юридические условия, отзывы или фото. Не копировать чужие данные/секреты.
3. **Архитектура и дизайн.** Реальные фирменные цвета, логотип, материалы, понятный mobile-first сценарий; главная с понятным CTA, карточки, подробности, категории, контакты, FAQ, отдельные полезные статьи, реальные фото в WebP (оригиналы отдельно). Отзывы со ссылками на источник и без вымышленных оценок. Доступность: читаемость, клавиатура, фокус, alt, контраст. Статический сайт, когда он достаточен; сервер лишь для работающей логики.
4. **Демо и приемка.** Папка `websites/<slug>/` для самостоятельного чистового демо без чужих персональных данных. Не создавать отдельный репо для каждого демо. Публичная клиентская версия не содержит тестовых бейджей и отладочных строк; незавершенный проект не индексируется. Неподтвержденные действия/цены не показывать как рабочие. Боевой код хранится в отдельном клиентском репо, с собственным Cloudflare и передачей доступа владельцу.
5. **SEO и контент.** Одна каноническая версия URL, уникальные title/description, H1, hreflang для реально переведенных страниц, sitemap/robots, OG, структурированные данные только из подтвержденных фактов. Каждая статья отвечает на реальный запрос и ведет к релевантному действию, а не к общему рекламному тексту. До запуска отключать index; после принятия проверить 200, canonical, sitemap и индексацию. Метрики: запросы, клики, конверсии; не обещать органический трафик без проверки.
6. **Сдача и сопровождение.** Собрать точный commit, проверить отображение с телефона и компьютера, повторить критический маршрут, документировать URL, идентификатор релиза, rollback, что реально подтверждено, что требует владельца. Сдать инструкции на английском и языке владельца, с экранами именно проекта. Владелец самостоятельно делает первую настоящую редакцию и видит ее на публичной странице.

## 2. Референсная архитектура для гостиницы

```
guest static pages / Cloudflare Pages
  ├─ approved content + optimized photos
  ├─ room → availability / direct booking provider (optional)
  ├─ contact/WhatsApp enquiry (not a reservation)
  └─ scoped public content projection
owner /manage/start/ → Cloudflare Access (owner email + OTP)
  ├─ private draft UI and preview (EN + local language)
  ├─ isolated media, validation, publish/receipt/restore
  ├─ D1 or equivalent private/public storage boundary
  └─ official PMS/channel admin for prices and availability
```

- Source content and build reproducible from repository; keep original and generated files distinct. Every guest page is stable even when editor disabled. Route all CTA to agreed booking or enquiry endpoint. If no authorized booking provider: enquiry and external link only. Do not fake instant availability.
- Direct booking, OTA mapping/sync and hosted payment are separate deliverables, never implicitly included in a site. Real provider contract, country eligibility, currency, room/rate IDs, actual data and acceptance needed. Native cross-origin iframe cannot be customized arbitrarily; use supported parameters and fallback, never attach an invented booking confirmation. A confirmation is not proof of payment.
- Cloudflare owner account, protected editor and least-privilege bindings. Site editor controls editorial fields only. Global contact changes, legal/financial facts, new real physical rooms and access changes require separate confirmation; don't let a generic CMS overwrite them.
- Business-card QR destination is a separate stable URL; preserve printed QR and verify redirect without sending message. Updating destination does not automatically update printed phone or site-wide facts.

## 3. Modular owner editor (capability-based)

| Module | Data and guest result | Acceptance |
|---|---|---|
| Rooms and room details | Physical ID, actual occupancy/beds, descriptions, approved photos | Detail + list match, price source unchanged |
| Room media | Original/additional image, alt, order, cover, hide/restore | Correct room only, original untouched, mobile gallery; unauthorized object denied |
| Services and offers | Approved titles, details, price or enquiry, currency/unit, category | Correct listing/card; no duplicate |
| Experiences and tours | Existing items plus separately scoped new catalog | Draft and publish; no fake tours or prices |
| Standalone pages and navigation | Unique slug, content blocks, approved menu | Correct direct URL, menu, canonical, sitemap; no collisions |
| Existing pages and FAQ | Explicit allowlist of sections; no free editing of protected legal content | Unrelated HTML unchanged; QR and CTA intact |
| Journal | Metadata, body, categories, cover, archive/restore | Article + card + sitemap agree; archive noindex and removal |
| Media | Rights, credit, alt, verified formats and sizes | Private upload never exposed; decoded exact approved bytes go public |
| QR | Stable printed link, approved mode/destination and restore | Redirect/readback, no message or payment |
| Rates and availability | Source-of-truth owner/PMS | Native calendar readback; distinct from editorial fields |

**Editor workflow**: select existing object → save private draft → read exact revision → preview → publish selected scope only → verify public content independently → receipt. Use revision/CAS, idempotency key and expected baseline; conflict fails closed, old version remains public, draft stays saved. Archive/restore writes immutable new revision, not destructive deletion. A publication failure must not present "success". Keep public projection and private draft distinct; no broad publish switch.

**Media policy:** keep private originals out of public static build, normalize approved uploads to size/format allowed by the server, verify actual dimensions, digest and ownership; check browser image variants (including WebP metadata/extended container), stripping metadata where appropriate. Scoped public URL must serve only approved current media and reject cross-object requests. Never substitute generated room or furniture for actual photos without explicit labeling and agreement.

## 4. Implementation and verification order

| Gate | Required evidence |
|---|---|
| Baseline | Exact deployed ref, guest URL/status/hash, current bindings/variable types, rollback target; backup where supported |
| Local build | Clean reproducible build from exact main, asset manifest, no missing/extra sensitive files, valid links and SEO |
| Unit/API | Real handlers with isolated database fixtures; valid changes, unauthorized and cross-object denial, stale revision, conflict, rollback, archive/restore, failed verification |
| Browser | Actual Chromium at 320/390/1440 px, EN + local language, every visible critical control, upload/preview/publish/readback, no overflow or hidden fields; never call static mock an E2E |
| Provider | Separate authorized tests of direct booking, channel direction, real receipt and agreed payment; no artificial purchases or fake guests on production |
| Compatibility release | Deploy exact bundle plus manifest on client's Cloudflare; optional new scopes off; guest baseline identical where unchanged, protected paths still protected |
| Schema + gradual activation | Additive migrations only, count/check prior records, no secret or existing bindings changes, scoped flags individually enabled only after verification; no global publishing |
| Production readback | Confirm canonical deployment success/functions, public routes anonymously, auth-owned UI and data in read-only first; compare agreed unchanged baseline; no unauthorized writes |
| Owner acceptance | First genuine content change approved by owner, verify public result; if appropriate restore; handbook and limitations accepted |

Pass criteria should explicitly separate `source-verified`, `deployed`, `signed-in readback`, `real owner publish verified`, `integration separately accepted`. Never claim the whole site or external provider completed when only local tests pass. Avoid spending client compute/CI budgets after handover.

### Blank project passport / acceptance record

```yaml
project: ""
owner_approved_scope: []
languages: [en]
public_origin: ""
owner_origin: ""
editor_modules: []
sources_of_truth:
  content: ""
  rates: ""
  availability: ""
  contacts: ""
integrations:
  direct_booking: {status: not_requested, provider: ""}
  ota: {status: not_requested, mappings: []}
  payments: {status: not_requested, method: ""}
release:
  source_commit: ""
  deployment_id: ""
  rollback_id: ""
  static_manifest: ""
  bindings_checked: false
  migrations: []
  enabled_scopes: []
qa:
  unit: ""
  browser: ""
  compiled: ""
  guest_baseline: []
  authenticated_readback: ""
  real_owner_publish: pending
handoff:
  guide: ""
  remaining_blockers: []
  next_owner_action: ""
```

## 5. Other business categories

Reuse the *process*, not a hotel data model. For a spa, gym, school, restaurant or travel company: use existing reservation/CRM provider if sound; publish real service, schedule, menu, catalog, FAQ and location; choose the CTA that matches real operations. In a retail project, inventory and payments require actual integration and ownership. For a consultancy, one qualified enquiry may be the goal. Always measure the actual bottleneck rather than auto-proposing a website or bot.

## 6. Reuse and governance

- Public demo repository is for safe examples, docs and public assets, not private owner cabinets, credentials, reservation data or client source code.
- The internal project standard and evidence live in the private operating repository; refer to the relevant approved project record. For a new client, initialize a clean source tree, recreate bindings/access with owner consent, transfer only reusable code and empty templates, never clone client data. The owner has control after handoff.
- When a new defect is discovered, add regression coverage and update the standard once. Record the actual evidence, not only a generic recommendation.
