# Cita Por Favor — Public Release Changelog (EN / RU)

Only public release changes are listed here. No personal data or private diagnostic logs are included.

---

## 9.26.0 — Zero-Cost Cl@ve Form Refresh, Madrid Sniper Schedule, `Cod. Oper.` Tracker & Calendar/WAF Upgrades

### English
- **Zero-Cost In-Place Cl@ve Form Refresh (`/acEntrada`)**: When checking via Cl@ve and the authenticated applicant form already displays the *"no hay citas disponibles"* banner, subsequent checks refresh `/acEntrada` directly via a clean `GET` inside the active session instead of restarting from Step 1 and bouncing through `pasarela.clave.gob.es` — spending **0 daily NIE attempts** and reducing F5 WAF session pressure.
- **Madrid-Time Sniper Schedule & Hybrid Mode (`Gestión Migratoria` + 24/7 `Toma de Huellas`)**: Added configurable `Europe/Madrid` drop windows (default `09:01, 11:31, 14:01`) for `Expedición de Tarjetas (Gestión Migratoria)`:
  - **Hybrid Mode** (when `Toma de Huellas` + `Gestión Migratoria` are checked together): watches `Toma de Huellas` continuously on schedule while firing `Gestión Migratoria` at the exact Madrid drop windows (retrying up to 4 times within the 15-minute window on peak-hour HTTP 5xx or session timeouts).
  - **Standalone Sniper Mode** (when only `Gestión Migratoria` is checked): sleeps between scheduled Madrid windows so daily NIE attempts are not burned between drops.
- **Daily NIE Request & `Cod. Oper.` Tracker (`Europe/Madrid`)**: Added a compact clickable summary bar in the panel's Status Card showing today's submitted NIE requests, clean verdicts, 0-cost Cl@ve banner checks, active `Cod. Oper.` restrictions, automatic **mid-day restriction lift detection**, and an optional pause until `00:00` Madrid for unscheduled non-Cl@ve checks.
- **Safe Calendar & 3-Slot Radio + CAPTCHA Handling & Full Review Checkboxes**:
  - Recognizes both `#VistaMapa_Datatable` / `.ui-datepicker` calendar booking layouts and 3-slot radio pages (with or without CAPTCHA).
  - Highlights clickable `LIBRE` time slots and enabled calendar days and focuses the CAPTCHA input without prematurely clicking `confirmarHueco` or `Siguiente` while the CAPTCHA code is empty.
  - Automatically checks all final review checkboxes (`#chkTotal`, `#enviarCorreo`, `#aceptaRgpd`) while leaving SMS OTP and final `Confirmar` to the user, and recognizes `Nº de Justificante de cita` confirmation pages.
- **HTTP 5xx / `@firma` Recovery, Adaptive 429 Cushion, `;jsessionid` & `Salir` In-Session Exit**:
  - Quietly recovers from HTTP `500 / 502 / 503 / 504 / 408` and `@firma` certificate validation errors without triggering false Cl@ve voice alerts or 429 reload loops.
  - Expands F5 WAF / HTTP 429 detection (never misclassifying CAPTCHA pages as WAF blocks) and adds an adaptive `+30s` pace cushion after HTTP 429 responses.
  - Strips Tomcat `;jsessionid` path parameters, auto-dismisses overlapping cookie banners, and uses `Salir` / `salirInicio` for clean in-session exits when `Volver` is absent.
- **`Recogida de Tarjeta` Lot Number, Multi-Office Rotation & `DNI` Support**: Extracts and displays the office's public `último lote recibido` card batch number on `acInfo` and in the check log, rotates selected pickup offices automatically when 2+ offices are checked for `Recogida`, adds `DNI` to document types (`NIE` / `PASSPORT` / `DNI`), and makes nationality matching accent-insensitive and safe when blank.
- **Trusted Page-Interaction Auto-Pause & `08:15` Madrid Morning Auto-Resume**: Automatically pauses checking when you manually type or click controls on the site page outside the panel (ignoring scrolling, blank background clicks, and `F5` reloads), with a one-click **Resume Checking** button and automatic morning resume at `08:15` Madrid time for overnight pauses.

### Русский
- **Обновление экрана Cl@ve на месте без траты дневного лимита NIE (`/acEntrada`)**: если при входе через Cl@ve на экране заявителя уже висит баннер *«no hay citas disponibles»*, следующая проверка той же услуги обновляет `/acEntrada` чистым `GET`-запросом внутри текущей сессии без выхода на Шаг 1 и повторного редиректа через `pasarela.clave.gob.es` — **0 трат дневного лимита попыток на NIE** и минимум нагрузки на F5 WAF.
- **Расписание снайпера по Мадриду и гибридный режим (`Gestión Migratoria` + `Toma de Huellas` 24/7)**: настраиваемые часы выброса слотов по времени `Europe/Madrid` (по умолчанию `09:01, 11:31, 14:01`) для `Expedición de Tarjetas (Gestión Migratoria)`:
  - **Гибридный режим** (отмечены `Toma de Huellas` + `Gestión Migratoria`): круглосуточно следит за `Toma de Huellas` по выбранному ритму и прицельно проверяет `Gestión Migratoria` строго в заданные часы по Мадриду (до 4 быстрых повторов внутри 15-минутного окна при пиковых ошибках 500/502/503).
  - **Одиночный снайпер** (отмечена только `Gestión Migratoria`): спит между заданными окнами по Мадриду, не сжигая дневной лимит запросов NIE.
- **Трекер дневных запросов NIE и статуса `Cod. Oper.` (по времени Мадрида)**: в карточку статуса добавлена компактная раскрывающаяся строка учёта отправленных за день запросов NIE, чистых ответов, проверок баннера Cl@ve (0 трат лимита), активного ограничения `Cod. Oper.`, автоматического определения **снятия ограничения среди дня** и опциональной паузы до `00:00` Мадрида вне расписания.
- **Безопасная работа с календарём слотов, радиокнопками с капчей и всеми галочками финала**:
  - Распознаёт как календарную сетку (`#VistaMapa_Datatable` / `.ui-datepicker`), так и классические радиокнопки `rdbCita` (с капчей и без).
  - Подсвечивает слоты `LIBRE` и доступные дни календаря, фокусирует поле капчи и не отправляет пустую капчу преждевременным кликом по `LIBRE` или `Siguiente`.
  - На финальном экране проверки автоматически отмечает все чекбоксы (`#chkTotal`, `#enviarCorreo`, `#aceptaRgpd`), оставляя SMS-код и `Confirmar` человеку, а после подтверждения распознаёт страницу по `Nº de Justificante de cita`.
- **Обработка HTTP 5xx / `@firma`, адаптивный запас после 429, `;jsessionid` и мягкий выход через `Salir`**:
  - Серверные ошибки `500 / 502 / 503 / 504 / 408` и сбои проверки сертификата `@firma` больше не вызывают ложную тревогу Cl@ve и циклы рестартов.
  - Расширено распознавание WAF / 429 (с защитой от ложного срабатывания на страницах капчи) и добавлена адаптивная прибавка `+30 с` к темпу после HTTP 429.
  - Поддержаны URL с `;jsessionid`, авто-закрытие перекрывающей плашки cookies и выход внутри сессии через `Salir` / `salirInicio`, когда кнопки `Volver` нет.
- **Номер лота `Recogida de Tarjeta`, перебор офисов выдачи и документ `DNI`**: публичный номер последнего полученного лота карт (`último lote recibido`) с экрана `acInfo` показывается в статусе и журнале; при выборе 2+ офисов для `Recogida` скрипт перебирает их по очереди; в типы документа добавлен `DNI` (`NIE` / `PASSPORT` / `DNI`); выбор страны стал нечувствительным к диакритикам и безопасным при пустом поле.
- **Авто-пауза при ручных действиях на странице и утреннее авто-возобновление в `08:15` по Мадриду**: печать в полях сайта или клик по элементам формы вне панели ставит аккуратную авто-паузу (клики по фону, прокрутка и `F5` паузу не вызывают) с кнопкой **«Возобновить проверку»** и автоматическим утренним стартом в `08:15` Мадрида после ночной паузы.

---

## 9.25.5 — Cl@ve SAML Error Auto-Recovery & F5 WAF Booking Pace Fixes

### English
- **Cl@ve SAML Error Auto-Recovery (`pasarela.clave.gob.es`)**: When the Cl@ve gateway fails with `Invalid session for the SAML request` or `Se ha producido un error`, the script now automatically detects the error, waits 6 seconds, and redirects back to the appointment start page to cleanly restart from Step 1. Includes a 3-strike circuit breaker (stops and alerts if Cl@ve fails 3 times in a row) and logs any SAML bounce in the check journal.
- **Humanized Office & Slot Selection Pace**: Increased the post-selection delay before clicking `Siguiente` on Step 3.5 (`#idSede` office selection) and Step 4 (`rdbCita` slot selection) from a fixed `700 ms` (`0.7s`) to a randomized `1400–2200 ms` (`1.4–2.2s`) so the F5 BIG-IP firewall does not reject `acVerFormulario` when slots appear.
- **Humanized Contact Form Pace (`acOfertarCita`)**: Restored `contactFillMinSec` / `contactFillMaxSec` on Step 5 (Phone & Email) from `0.5–1.0s` back to the natural `0.9–1.9s` per field (~5–6s total) so F5 WAF does not block `/acOfertarCita` when submitting contact details.
- **Safe Default Boost Interval (`145s`)**: Updated the default Boost interval (`boostSec`) from `60s` to `145s` (with a one-time migration for `<145s`) so continuous Boost with `±15%` jitter stays safely within the `≤5 checks per 11 minutes` WAF limit.

### Русский
- **Авто-восстановление при ошибке SAML на Cl@ve (`pasarela.clave.gob.es`)**: если шлюз Cl@ve выдаёт `Invalid session for the SAML request` / `Se ha producido un error`, скрипт ждёт 6 секунд и автоматически возвращает вкладку на стартовую страницу записи для чистого перезапуска с Шага 1 (с отсечкой после 3 ошибок подряд и записью в журнал).
- **Человеческая пауза при выборе офиса и слота**: задержка перед нажатием `Siguiente` на Шаге 3.5 (`#idSede`) и Шаге 4 (`rdbCita`) увеличена с фиксированных `0.7 с` до случайных `1.4–2.2 с`, чтобы файрвол F5 не отклонял `acVerFormulario` в момент находки.
- **Человеческий темп ввода телефона и почты (`acOfertarCita`)**: паузы `contactFillMinSec` / `contactFillMaxSec` на Шаге 5 возвращены с `0.5–1.0 с` к безопасным `0.9–1.9 с` между полями, чтобы F5 WAF не блокировал отправку контактов (`/acOfertarCita`).
- **Безопасный интервал Форсажа по умолчанию (`145 с`)**: дефолтный интервал `boostSec` увеличен с `60 с` до `145 с` (с разовой миграцией старых значений `<145 с`), чтобы при включённом форсаже темп с учётом разброса `±15%` не превышал порог WAF (≤5 проверок за 11 минут).

---

## 9.25.1 — Step-by-Step Mode & Certificate Login Fixes / Фиксы пошагового режима и входа сертификатом

### English
- **Step-by-Step Mode**: The applicant details and phone/email screens now fill step-by-step when clicking "Next Step" (Copy → fields/country → submit).
- **Digital Certificate Login (`eIdentifier`)**: If the Chrome certificate selection dialog is not confirmed in time and the first screen loops, the checker no longer stops immediately — it calls via voice alert ("Please confirm your digital certificate in the Chrome dialog"), waits, and retries later. Auto-clicking `eIdentifier` now also works on fast returns from the Cl@ve gateway.
- **Setup Guide**: Added instructions for fixing `NET::ERR_CERT_AUTHORITY_INVALID` (missing intermediate certificate chain) on Windows and macOS.

### Русский
- Пошаговый режим: экраны заявителя и телефона теперь заполняются по кнопке «Следующий шаг» — по одному шагу за нажатие (Copiar → поля/страна → отправка). Раньше заполнение в пошаговом режиме молча не работало.
- Вход сертификатом (eIdentifier): если окно Chrome с выбором сертификата не подтверждено и первый экран сайта уходит по кругу, чекер больше не останавливается сразу — голосом позовёт «Подтверди сертификат в окне Chrome», подождёт и повторит проверку позже. Авто-клик eIdentifier теперь срабатывает и при быстром возврате с платформы Cl@ve.
- Добавлен раздел SETUP про ошибку «Ваше подключение не защищено» (неполная цепочка сертификата сайта) с лечением для Windows и macOS.

---

## 9.25 — Asignación de NIE Service / Услуга asignación de NIE

### English
- **New service `ASIGNACIÓN DE NIE (Policía — first-time NIE number)`**: Checkbox in "Search Settings", rotates with other selected services as usual. Select "PASSPORT" in "Edit My Personal Details" when booking this service.
- **Autofill fix**: Selecting "PASSPORT" now properly clicks the document type radio button before filling the passport number.

### Русский
- Новая услуга «ASIGNACIÓN DE NIE (Policía — первое получение номера)» — первичное назначение номера NIE: галочка в «Настройках поиска», чередуется с остальными услугами как обычно. Для записи по этой услуге в «Изменить мои данные» выберите документ «Паспорт» — NIE у заявителя ещё нет.
- Фикс заполнения: при выборе «Паспорт» поле номера документа на сайте оставалось в формате N.I.E. и не принимало номер — теперь тип документа выбирается настоящим кликом, номер подставляется сразу.
- Спасибо за идею и проверку беты — Milana R.

---

## 9.24 — Booking for Another Person via Cl@ve / Запись другому человеку при входе через Cl@ve

### English
- When logging in via Cl@ve / certificate, you can now choose **"Booking appointment for"**: *"Myself (Cl@ve owner)"* or *"Another person (from 'My Personal Details')"*. When booking for another person, "Copiar a datos solicitante" is skipped and the applicant's name, NIE/passport, and birth year are filled from "My Personal Details".

### Русский
- При входе через Cl@ve/сертификат скрипт больше не привязан к владельцу: в «Настройках поиска» появился выбор «Кому записываемся» — «Себе (владелец Cl@ve)», как раньше, или «Другому человеку (из «Мои данные»)». При выборе «другому» кнопка «Copiar a datos solicitante» не нажимается, а имя, NIE и год рождения заявителя вписываются из «Моих данных»: своим сертификатом можно записать партнёра или члена семьи.
- Спасибо за идею и первую реализацию — Konstantin Chukreev (chukrello, PR #2).

---

## 9.23 — Recogida de Tarjeta (TIE) & Confirmation Screen / Услуга recogida de tarjeta и экран подтверждения

### English
- Added **`RECOGIDA DE TARJETA (TIE)`** service for picking up ready TIE cards.
- Recognizes the **`CITA CONFIRMADA`** screen after clicking Confirmar: shows green confirmed status, stops checking, silences voice alerts, and logs the confirmation.

### Русский
- Новая услуга «RECOGIDA DE TARJETA (TIE)» — получение готовой карточки: в некоторых отделениях на это тоже нужна сита. Галочка — в «Настройках поиска», чередуется с остальными услугами как обычно.
- Экран «CITA CONFIRMADA» после Confirmar теперь распознаётся: зелёный статус «СИТА ПОДТВЕРЖДЕНА», тихая остановка проверки, запись в журнал.
- Любая остановка проверки теперь гарантированно глушит голосовое оповещение.

---

## 9.22 — Multi-Office Selection / Выбор офисов галочками

### English
- Replaced single-office dropdown with checkboxes in **"Office Selection"**: none checked = whole province (any office); 1 checked = checks only that office; 2+ checked = checks whole province (`Cualquier oficina`) and books only selected offices (with optional *"If selected offices have no slots — take any"* fallback).

### Русский
- Секция «Офисы, которые проверяем»: вместо одного офиса из списка — галочки. Ничего не отмечено = вся провинция (запишетесь в любой офис со свободным слотом); один офис = проверка только его; два и больше = каждый заход проверяет всю провинцию, но записывает только в отмеченные офисы — чужие пропускает и продолжает проверку.
- Галка «Если выбранных офисов нет — брать любой» (видна при двух и более отмеченных офисах) разрешает записаться в любой предложенный офис.
- Записывать вас в чужой офис без этой галки скрипт больше не будет.

---

## 9.21 — Support & Feedback / Поддержка и обратная связь

### English
- Added support link at the bottom of the panel, GitHub Discussions links, document type selector (`NIE` / `PASSPORT`), and empty default country field.

### Русский
- Внизу панели появилась компактная кнопка «Написать в поддержку».
- В README и инструкции добавлены ссылки на GitHub Discussions и правила безопасной диагностики без личных данных.
- Тип документа выбирается из списка: NIE или PASSPORT.
- Страна больше не имеет значения по умолчанию: её задаёт сам пользователь.

---

## 9.20 — Initial Public Release / Первый публичный выпуск

### English
- Published Cita Por Favor as a local userscript for checking Extranjería appointment availability in Barcelona, along with setup, privacy, and safe-use guides.

### Русский
- Cita Por Favor опубликован как локальный userscript для проверки доступности citas в Барселоне.
- Добавлены публичные инструкции, правила приватности и безопасного использования.
