# EDNAPushXCE

Библиотека предназначена для интеграции в расширение Notification Content Extension приложения.

Библиотека не предполагает взаимодействия с кодом расширения приложения.

Для интеграции достаточно подключить библиотеку к расширению, заменить код основного класса расширения на следующий:


**NotificationViewController.swift**
```swift
    import UIKit
    import UserNotifications
    import UserNotificationsUI
    import EDNAPushXCE

    class NotificationViewController: EDNANotificationViewController{
    }
```

Указать название extension-категории `ednaPushCategory` в файле `Info.plist` расширения, в параметре `NSExtension/NSExtensionAttributes/UNNotificationExtensionCategory`.

Убедиться, что для параметра `NSExtension/NSExtensionAttributes/UNNotificationExtensionDefaultContentHidden` указано значение `YES (1)`. Данный параметр позволяет скрыть информацию из оригинального уведомления при отображении расширенного вида.