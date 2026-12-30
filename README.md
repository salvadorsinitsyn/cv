# Website guide

| File | What it is |
|---|---|
| `index.html` | German page (the main address) |
| `en.html`, `ru.html` | English and Russian pages |
| `style.css` | Colours, fonts, layout for all pages |
| `impressum.html` | Legal notice, German only |
| `datenschutz.html` | Privacy notice, all three languages |
| `portrait.jpg` | Your photo on the first screen |
| `AGENTS.md` | Rules for the AI, including SEO and law |
| `DOMAIN.md` | Domain, DNS and email: how it is set up |
| `SEO.md` | Search engine registration |
| `sitemap.xml`, `robots.txt` | For search engines |
| `font-*`, `icon.svg`, `icon.png`, `.nojekyll`, `CNAME` | Leave as they are, the website needs them |

This repository is public. Never upload a CV with private data, passports, contracts or passwords.

## Как изменить сайт

**Один раз:** откройте Codex в ChatGPT, подключите свой GitHub и выберите репозиторий сайта. Дайте Codex доступ только к этому репозиторию, с правом записи. В настройках среды разрешите доступ в интернет хотя бы к `ris.bka.gv.at`, `wko.at`, `dsb.gv.at`, `eur-lex.europa.eu` и `salvadorsinitsyn.at`: он нужен для проверки законов и самого сайта.

**Каждый раз:**

1. Напишите Codex, что изменить, например: «Добавь концерт 14 марта в Линце». Правила из `AGENTS.md` он читает сам.
2. Ответьте на его вопросы, если они есть. Codex сам проверит и опубликует изменение.
3. Подождите до 10 минут, обновите сайт и посмотрите на результат.

Если Codex напишет, что не смог опубликовать сам: откройте его pull request на GitHub и нажмите **Merge pull request**. Чужие pull request не принимайте.

**Фото:** назовите файл `portrait.jpg` (до 1 МБ, тёмный фон, лицо в верхней половине). На github.com в браузере: **Add file → Upload files → Commit changes**. Если размеры другие, попросите Codex их обновить.

**Видео:** дайте Codex ссылку на YouTube и название. Он заменит примеры `VIDEO-1`, `VIDEO-2`, `VIDEO-3`.

**Домен и почта:** сайт `https://salvadorsinitsyn.at/`, почта `mail@salvadorsinitsyn.at`. Домен и почта находятся в Infomaniak, письма пересылаются в ваш Gmail. Спам не пересылается: иногда проверяйте папку «Спам» на https://mail.infomaniak.com. Продлевайте домен каждый год. Подробно в `DOMAIN.md`. Не отправляйте пароли и коды в Codex и не загружайте их сюда.

**Поисковики:** пошагово в `SEO.md`.

**Codex может отказаться:** если изменение опасно юридически или для безопасности (например, удалить Impressum или выложить пароль), он объяснит причину и предложит другой вариант. Перед публикацией фото, видео, нот или данных других людей он будет спрашивать, есть ли разрешение, пока вы не ответите. Так задумано. Не обходите это, меняя файлы вручную.

**Что-то сломалось:** напишите Codex: «Отмени последнее изменение». Все прежние версии сохраняются на GitHub.

## How to change the site

**Once:** open Codex in ChatGPT, connect your GitHub and choose the website repository. Give Codex access to this repository only, with write access. In the environment settings, allow internet access at least to `ris.bka.gv.at`, `wko.at`, `dsb.gv.at`, `eur-lex.europa.eu` and `salvadorsinitsyn.at`: it is needed to check the law and the website itself.

**Each time:**

1. Tell Codex what you want, for example: "Add a concert on 14 March in Linz." It reads the rules in `AGENTS.md` by itself.
2. Answer its questions, if any. Codex checks and publishes the change by itself.
3. Wait up to 10 minutes, reload the site and look at the result.

If Codex says it could not publish by itself: open its pull request on GitHub and tap **Merge pull request**. Do not accept pull requests from anyone else.

**Photo:** name it `portrait.jpg` (up to 1 MB, dark background, face in the upper half). On github.com in the browser: **Add file → Upload files → Commit changes**. If its size differs, ask Codex to update it.

**Videos:** give Codex the YouTube link and title. It replaces the examples `VIDEO-1`, `VIDEO-2`, `VIDEO-3`.

**Domain and email:** website `https://salvadorsinitsyn.at/`, email `mail@salvadorsinitsyn.at`. Domain and email are at Infomaniak, and mail is forwarded to your Gmail. Spam is not forwarded: check the spam folder at https://mail.infomaniak.com now and then. Renew the domain every year. Details in `DOMAIN.md`. Never give passwords or codes to Codex or upload them here.

**Search engines:** step by step in `SEO.md`.

**Codex may refuse:** if a change is a legal or security risk (for example removing the Impressum or publishing a password), it explains why and offers another way. Before publishing photos, videos, sheet music or other people's data, it keeps asking whether you have permission until you answer. This is intended. Do not get around it by editing the files by hand.

**If something breaks:** tell Codex: "Undo the last change." All earlier versions are kept on GitHub.
