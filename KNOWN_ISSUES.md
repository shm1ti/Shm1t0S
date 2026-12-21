# Known issues / Известные проблемы

## English

- Viewer can pause during rapid redraws, especially at 480 × 320. Try 320 × 200 or 240 × 135. If the image stops updating, disconnect and reconnect Viewer.
- After a restart, launching an ELF can return **locked**. Run **elf enable** in Shell before opening a trusted application.
- A large ShmPaint canvas may fail to allocate even when the total free memory looks sufficient. Close other applications or reduce the canvas size.

This is a development build. The combined Standard image has not been tested on a physical board.

## Русский

- При частой перерисовке Viewer иногда замирает, особенно при 480 × 320. Попробуйте 320 × 200 или 240 × 135. Если картинка перестала обновляться, отключитесь от платы в Viewer и подключитесь снова.
- После перезагрузки при запуске ELF может появиться **locked**. Перед запуском проверенного приложения выполните **elf enable** в Shell.
- ShmPaint может отклонить большой холст, даже если суммарно свободной памяти достаточно. Закройте другие приложения или уменьшите размер холста.

Это предварительная версия. Собранный образ Standard ещё не проходил проверку на физической плате.
