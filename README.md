# telegram-bot-skills

Переносимые скиллы (навыки) для Claude Code, собранные из реальной разработки Telegram-ботов на Python. Каждый скилл — папка в `skills/` с файлом `SKILL.md`: инструкция, которую Claude подгружает, когда задача под неё подходит.

## Скиллы

| Скилл | Когда применяется |
|---|---|
| [`deploying-telegram-bots-to-vps`](skills/deploying-telegram-bots-to-vps/SKILL.md) | Настройка и починка автодеплоя Python-Telegram-бота на VPS через GitHub Actions: push-to-deploy, перезапуск демона, «код на GitHub, а бот со старой версией», ошибки `git pull`/SSH на сервере. |

## Установка (глобально, для всех проектов)

Скиллы Claude Code ищет в `~/.claude/skills/`. Скопируй туда нужную папку скилла:

```bash
git clone https://github.com/<owner>/telegram-bot-skills.git
cp -r telegram-bot-skills/skills/* ~/.claude/skills/
```

Или подключи весь репозиторий одной папкой и обновляй через `git pull`:

```bash
git clone https://github.com/<owner>/telegram-bot-skills.git ~/.claude/skills/telegram-bot-skills
```

После этого Claude Code видит скилл по его `description` и применяет автоматически, когда задача совпадает.

## Как добавлять новые скиллы

Новый скилл — новая папка `skills/<имя>/SKILL.md` с YAML-заголовком (`name`, `description`). `description` начинается с «Use when…» и описывает **условия срабатывания**, а не пересказ содержимого. Подробности — навык `superpowers:writing-skills`.

## Лицензия

MIT — пользуйтесь и адаптируйте свободно.
