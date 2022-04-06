Плагин предоставляет возможность статического анализа кода с помощью [BSL Language Server](https://1c-syntax.github.io/bsl-language-server). 

![Пример](https://user-images.githubusercontent.com/9591731/72624479-1a567380-3958-11ea-9e5e-ed08ca994550.PNG)

Для изменения настроек BSL Language Server, необходимо разместить в корне проекта конфигурационный файл `.bsl-language-server.json`.  
_Изменить имя файла и его расположение можно в настройках плагина ![настройки](https://user-images.githubusercontent.com/9591731/72625957-d0bb5800-395a-11ea-9e8b-35a5145521b9.png)_

Структура и параметры конфигурационного файла приведены в документации [BSL Language Server](https://1c-syntax.github.io/bsl-language-server/features/ConfigurationFile). 

## Пример конфигурационного файла

Этот конфигурационный файл:

* Устанавливает язык сообщений диагностик - английский;
* Изменяет настройку диагностики [LineLength - Ограничение на длину строки](https://1c-syntax.github.io/bsl-language-server/diagnostics/LineLength.md), устанавливая предел длины строки в 140 символов;
* Отключает диагностику [MethodSize - Ограничение на размер метода](https://1c-syntax.github.io/bsl-language-server/diagnostics/MethodSize.md);
* Включает расчет диагностик в непрерывном режиме (computeTrigger = onType)

```json
{
  "$schema": "https://1c-syntax.github.io/bsl-language-server/configuration/schema.json",
  "language": "en",
  "diagnostics": {
    "computeTrigger": "onType",
    "parameters": {
      "LineLength": {
        "maxLineLength": 140
      },
      "MethodSize": false
    }
  }
}
```
