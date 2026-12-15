VERAN — ОСНОВНОЙ САЙТ

Это отдельный репозиторий основного публичного сайта. Не добавляйте сюда папку manager.

Публикация: загрузите ВСЁ содержимое архива в корень нового GitHub-репозитория и подключите этот репозиторий к отдельному сайту Netlify. Netlify автоматически использует netlify.toml, папку netlify/functions и package.json.

Netlify Environment variables (для сайта):
SUPABASE_URL = URL проекта Supabase
SUPABASE_SERVICE_ROLE_KEY = секретный серверный ключ Supabase (только в Netlify)

Дополнительно, если используете Telegram:
TELEGRAM_BOT_TOKEN
TELEGRAM_CHAT_ID

После добавления/изменения переменных сделайте новый deploy. Форма отправляет заявки в /.netlify/functions/create-lead.

Важно: SUPABASE_SERVICE_ROLE_KEY нельзя добавлять в GitHub, config.js, HTML или отправлять в чат. Не считайте отправку заявок рабочей, пока не отправите тестовую заявку и не увидите её в Supabase.
