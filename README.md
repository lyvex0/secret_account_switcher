# lyvex0 Plugins — AyuGram / exteraGram

Репозиторий плагинов для каталога AyuGram / exteraGram.

## Репозиторий для каталога

Добавьте в **Настройки → AyuGram/exteraGram Preferences → Плагины → Репозитории плагинов** один из адресов:

```text
https://github.com/lyvex0/secret_account_switcher
```

или напрямую индекс:

```text
https://raw.githubusercontent.com/lyvex0/secret_account_switcher/main/extera-plugins.json
```

После добавления обновите каталог, найдите **Secret Account** и нажмите **Установить**. Если клиент требует разрешение для сторонних источников, включите **Unknown sources / Неизвестные источники** в настройках плагинов.

## Плагины

### Secret Account — `secret_account_switcher`

Скрывает дополнительные аккаунты из боковой шторки AyuGram и переключает аккаунты по секретным кодовым фразам, отправленным в любой чат.

**Возможности:**

- скрытие дополнительных аккаунтов в `DrawerLayoutAdapter` (`accountNumbers` фильтруется до слота `0`, `accountsShown` принудительно выставляется в `False`);
- переход на скрытый аккаунт по фразе `.acc1`;
- возврат на основной аккаунт по фразе `.acc0`;
- управляющие сообщения отменяются и не отправляются в чат;
- настройки: включение скрытия, коды входа/возврата и номер слота скрытого аккаунта.

**Настройки:**

| Настройка | По умолчанию | Описание |
|---|---|---|
| `hide_enabled` | `True` | Скрывать дополнительные аккаунты в шторке |
| `secret_code` | `.acc1` | Фраза для перехода на скрытый аккаунт |
| `back_code` | `.acc0` | Фраза для возврата на основной аккаунт |
| `target_slot` | `1` | Номер слота скрытого аккаунта |

**Прямая ссылка на файл плагина:**

```text
https://raw.githubusercontent.com/lyvex0/secret_account_switcher/main/plugins/secret_account_switcher/secret_account_switcher.plugin
```

**Требования:** AyuGram на базе exteraGram с поддержкой Python-плагинов (Python 3.11, Xposed-хуки) и классом `org.telegram.ui.Adapters.DrawerLayoutAdapter`. Плагин использует только API, доступные в SDK `1.4.6.4` (`find_class`, `get_private_field`, `set_private_field`, `hook_all_methods`), без `get_method`/`get_field` из более новых сборок SDK.

**Автор:** [@vibe_coder](https://t.me/vibe_coder) · версия `1.0.1`

## Структура репозитория

```text
.
├── extera-plugins.json                  # индекс каталога (schema 1)
├── build_index.py                       # генерация индекса: sha256, размер, updated_at
├── plugins/
│   └── secret_account_switcher/
│       └── secret_account_switcher.plugin
```

Индекс `extera-plugins.json` генерируется скриптом `build_index.py` после каждого изменения файлов в `plugins/`.
