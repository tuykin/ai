# Как установить скилл

## Claude в браузере или на компьютере

1. Скачайте [chat-year-review.skill](https://github.com/tuykin/ai/raw/main/chat-year-review/chat-year-review.skill).
2. Проверьте, что в Settings → Capabilities включено «Code execution and file creation».
3. Откройте [claude.ai/plugins](https://claude.ai/plugins) → **Add** → **Upload plugin** и выберите файл. Если в меню у вас вместо Plugins раздел Customize, откройте Customize → Skills → **Upload skill**.
4. Убедитесь, что скилл включён.

На рабочем аккаунте Team или Enterprise загрузку скиллов может запретить администратор.

## Claude Code

```bash
git clone https://github.com/tuykin/ai.git
mkdir -p ~/.claude/skills
cp -r ai/chat-year-review ~/.claude/skills/
```

## Как запустить

Откройте новый чат, приложите `result.json` (Telegram) или файл WhatsApp и напишите:

> Сделай наш год в переписке. Я — [ваше имя], это чат с [имя, кто это].

## Если не работает

- **Файл не загружается:** переименуйте `.skill` в `.zip` и попробуйте снова.
- **Claude не использует скилл:** назовите его прямо: «используй скилл chat-year-review».
- **Ничего не помогло:** возьмите [промпт](PROMPT.md), он работает без установки.
