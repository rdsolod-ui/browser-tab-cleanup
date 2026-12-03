# Browser Tab Cleanup

Навык для Codex и Claude помогает работать в браузере, где открыты личные вкладки и параллельно выполняются задачи. Агент повторно использует свои рабочие вкладки и закрывает их по мере завершения работы. По отдельной просьбе он может разобрать вкладки прошлых задач.

Например, если вы и агент открыли одну и ту же страницу, агент сверит идентификаторы и закроет только свой экземпляр. Редактор с несохранённым текстом, страница для вашего просмотра и вкладка другой активной задачи останутся открытыми.

## Codex

Отправьте в Codex команду установки версии 1.0.1.

```text
$skill-installer https://github.com/rdsolod-ui/browser-tab-cleanup/tree/v1.0.1/plugins/browser-tabs/skills/browser-tab-cleanup
```

В новом чате вызовите `$browser-tab-cleanup`.

## Claude Code

Выполните в Claude Code по очереди.

```text
/plugin marketplace add rdsolod-ui/browser-tab-cleanup
/plugin install browser-tabs@browser-tab-skills
/reload-plugins
```

Вызовите `/browser-tabs:browser-tab-cleanup`. Этот же навык Claude Code может выбрать по описанию задачи. [Установка плагинов в Claude Code](https://code.claude.com/docs/en/discover-plugins)

Если Claude Code сообщает, что не может найти Git, выполните эти команды в терминале.

```console
git clone --depth 1 --branch v1.0.1 https://github.com/rdsolod-ui/browser-tab-cleanup.git
claude plugin marketplace add ./browser-tab-cleanup
claude plugin install browser-tabs@browser-tab-skills
```

Оставьте скачанную папку на месте, пока используете её как локальный каталог плагинов. Если сеанс Claude Code был открыт во время установки, выполните в нём `/reload-plugins`.

## Claude

Скачайте [browser-tab-cleanup.zip из выпуска v1.0.1](https://github.com/rdsolod-ui/browser-tab-cleanup/releases/download/v1.0.1/browser-tab-cleanup.zip). В разделе **Customize → Skills** выберите загрузку навыка, укажите ZIP и включите навык. Используйте архив с именем `browser-tab-cleanup.zip`. В архив исходного кода GitHub также входят файлы каталога плагинов. [Инструкция Claude по пользовательским навыкам](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)

## Что изменилось в 1.0.1

Навык учитывает стартовую вкладку, которую Playwright MCP может создать при подключении. Для проверки закрытия он использует ответ команды закрытия или отдельный список вкладок браузера. Некоторые версии Playwright MCP при запросе списка в пустом сеансе открывают новую страницу. Для скриптов с повторными запусками описана проверка этого случая и выхода по ошибке.

## Попробовать

> Проверь страницы документации и закрой временные вкладки после проверки. Страницу с итоговым примером оставь мне.

> Посмотри открытые вкладки в моём рабочем профиле. Закрой те, которые агент открыл для уже завершённых задач. Мои вкладки оставь.

Для работы нужен уже подключённый браузерный инструмент, который видит нужный профиль и умеет перечислять и закрывать вкладки. Если доступ ограничен или происхождение вкладки установить не удалось, агент укажет это в ответе. Навык состоит из [одного файла инструкций](plugins/browser-tabs/skills/browser-tab-cleanup/SKILL.md) и выполняется во время работы агента.
