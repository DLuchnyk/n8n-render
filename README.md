# n8n on Render (Docker) + Postgres (Neon/Supabase) + Telegram Bot

Готовий мінімальний репозиторій для деплою **n8n** на **Render** з підключенням до **Postgres** (Neon/Supabase) і налаштуванням **Telegram-бота**.

## 🚀 Швидкий старт

1. **Створи базу Postgres** (Neon або Supabase — безкоштовні плани):
   - Створи **database** (наприклад `n8n`) і користувача (`n8n_user`).
   - Отримай параметри підключення: `HOST`, `PORT=5432`, `DATABASE`, `USER`, `PASSWORD`.
   - У більшості випадків **SSL обов’язковий**. Залиш `DB_POSTGRESDB_SSL=true`.

2. **Форкни або завантаж цей репозиторій у GitHub.**

3. **Деплой у Render**:
   - Перейди до [https://render.com](https://render.com) → **New + → Web Service**.
   - Під’єднай GitHub і обери цей репозиторій.
   - **Environment: Docker** (Render автоматично знайде `Dockerfile`).
   - Додай **Environment Variables** (див. список нижче).
   - Деплой. Після деплою Render видасть URL виду `https://your-service.onrender.com`.

4. **Зайди в n8n UI**:
   - Відкрий Render URL у браузері.
   - Увійди з обліковими даними з `N8N_BASIC_AUTH_*`.

5. **Створи Telegram-бота**:
   - У Telegram напиши **@BotFather** → `/newbot` → отримаєш **BOT_TOKEN**.
   - (Рекомендовано) Задай **secret token** для вебхука (будь-який рядок), наприклад `tg_secret_2025`.

6. **Налаштуй Telegram у n8n** (два шляхи):

   **A) Через ноду *Telegram Trigger***  
   - Створи креденшл `Telegram` із `BOT_TOKEN`.
   - Додай ноду **Telegram Trigger** та збережи/активуй воркфлоу — n8n сам зареєструє вебхук на `WEBHOOK_URL`.

   **B) Ручна реєстрація вебхука**  
   - Після деплою встанови `WEBHOOK_URL=https://your-service.onrender.com/` в Render (Env Vars).
   - Виконай (локально) команду:
     ```bash
     curl -X POST "https://api.telegram.org/bot<YOUR_BOT_TOKEN>/setWebhook"            -H "Content-Type: application/json"            -d '{"url":"https://your-service.onrender.com/","secret_token":"tg_secret_2025","drop_pending_updates":true}'
     ```
   - Потім у воркфлоу використай **Webhook Trigger** або **Telegram Trigger**.

---

## 🔐 Рекомендовані змінні середовища (Render → *Environment*)

**Безпека та сервер:**
- `N8N_BASIC_AUTH_ACTIVE=true`
- `N8N_BASIC_AUTH_USER=<твій-логін>`
- `N8N_BASIC_AUTH_PASSWORD=<сильний-пароль>`
- `N8N_ENCRYPTION_KEY=<сильний-32-символьний-ключ>`
- `N8N_PROTOCOL=https`
- `N8N_PORT=5678`
- `N8N_HOST=<твій onrender.com хост без https>`
- `WEBHOOK_URL=https://<твій onrender.com хост>/`

**Postgres:**
- `DB_TYPE=postgresdb`
- `DB_POSTGRESDB_HOST=<neon/supabase host>`
- `DB_POSTGRESDB_PORT=5432`
- `DB_POSTGRESDB_DATABASE=n8n`
- `DB_POSTGRESDB_USER=<db user>`
- `DB_POSTGRESDB_PASSWORD=<db password>`
- `DB_POSTGRESDB_SCHEMA=public`
- `DB_POSTGRESDB_SSL=true`
- *(за потреби)* `DB_POSTGRESDB_SSL_REJECT_UNAUTHORIZED=false`

**Опції:**
- `N8N_DIAGNOSTICS_ENABLED=false` (вимкнути телеметрію)

> **Чому Postgres, а не SQLite?**  
> На Render free немає персистентного локального диска. Postgres (Neon/Supabase) гарантує збереження даних при рестартах/деплоях.

---

## 🧰 Корисні поради

- **Бекапи воркфлоу**: періодично експортуй JSON (Project → Export) і зберігай у Git.
- **Custom domain**: можеш підв’язати власний домен у Render → Settings → Custom Domains (необов’язково).
- **Rate limits**: якщо бот виросте, розглянь Upstash Redis (free tier) для кешу/черг.
- **Безпека вебхука Telegram**: якщо реєструєш вручну — використовуй `secret_token` і перевіряй заголовок `X-Telegram-Bot-Api-Secret-Token` у власних endpoint’ах.

---

## 🧪 Локальний запуск (для тесту)
1) Скопіюй `.env.example` → `.env` і заміни значення.  
2) Запусти:
```bash
docker run -it --rm       -p 5678:5678       --env-file .env       -e DB_TYPE=postgresdb       n8nio/n8n:latest
```
або через docker-compose (створи власний `docker-compose.yml`).

Відкрий http://localhost:5678 (для локального тесту потрібен тунель/HTTPS, якщо тестуєш Telegram webhook).

---

## ❓Питання
Якщо щось не стартує на Render:
- перевір **Logs**, 
- звір `DB_*` змінні,
- переконайся, що `N8N_HOST` і `WEBHOOK_URL` вказують на актуальний Render-домен після деплою.
