# EDNAPushXNEHelper

Основной класс библиотеки EDNAPushXNE для интеграции в Notification Service Extension приложения.
Представляет собой синглтон для взаимодействия с библиотекой.

Методы класса
<table>
<tr><td>
<b>.didReceive</b>
</td></tr>
<tr><td>

  ```swift
EDNAPushXNEHelper.didReceive(
  request: UNNotificationRequest, 
  withContentHandler:(UNNotificationContent) -> Void
  )
  ```
</td></tr>
<tr><td>

Метод предназначен для передачи системного вызова метода `.didReceive` расширения в библиотеку, для обработки и отображения входящего уведомления
</td></tr>
<tr><td>

Параметры:
- `request` - данные сообщения, переданные в системном вызове `.didReceive`
- `contentHandler` - замыкание, переданное в системном вызове `.didReceive`
</td></tr>
</table>
<table>
<tr><td>
<b>.serviceExtensionTimeWillExpire</b>
</td></tr>
<tr><td>

  ```swift
EDNAPushXNEHelper.serviceExtensionTimeWillExpire()
  ```
</td></tr>
<tr><td>

Метод предназначен для передачи системного вызова метода `.serviceExtensionTimeWillExpire` расширения в библиотеку, для приостановки обработки, в случае наступления системного таймаута на обработку
</td></tr>
</table>
<table>
<tr><td>
<b>.libVersion</b>
</td></tr>
<tr><td>

  ```swift
EDNAPushXNEHelper.libVersion() -> String
  ```
</td></tr>
<tr><td>

Метод возвращает версию используемой библиотеки в строковом виде
</td></tr>
</table>


### Минимальный код интеграции

Ниже представлен минимальный код расширения Notification Service Extension

**NotificationService.swift**
```swift
import UserNotifications
import EDNAPushXNE

class NotificationService: UNNotificationServiceExtension {
    override func didReceive(_ request: UNNotificationRequest, withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void) {
        EDNAPushXNEHelper.didReceive(request, withContentHandler: contentHandler)
    }
    
    override func serviceExtensionTimeWillExpire() {
        EDNAPushXNEHelper.serviceExtensionTimeWillExpire()
    }
}
```