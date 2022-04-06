# EDNAPushX

Основной класс библиотеки EDNAPushX для приложения. Представляет собой синглтон для взаимодействия с библиотекой.

Требует обязательной инициализации при запуске приложения. Методы `setOnPushReceived`, `setOnPushAction`, `setDidRegister` будут иметь эффект только, если были вызваны до инициализации библиотеки методом `initWithLaunchOptions`.

Методы класса

<table>
<tr><td>
<b>.initWithLaunchOptions</b>
</td></tr>
<tr><td>

  ```swift
EDNAPushX.initWithLaunchOptions(
  options:[UIApplication.LaunchOptionsKey : Any]?, 
  appId:String, 
  settings:[String : Any]?
  )
  ```
</td></tr>
<tr><td>

Метод инициализации библиотеки. Должен быть вызван при запуске приложения в методе `application(_:didFinishLaunchingWithOptions:)`  
Все методы для передачи замыканий, позволяющих обрабатывать события библиотеки, должны быть вызваны до вызова метода инициализации
</td></tr>
<tr><td>

Параметры:
- `options` - опции запуска приложения переданные в метод `application(_:didFinishLaunchingWithOptions:)`
- `appId` - уникальный ключ приложения в сервисе edna
- `settings` - настройки библиотеки:
- - `auto_register` – автоматическое поднятие диалога на разрешение push-уведомлений для приложения. `true` - диалог на разрешение уведомлений будет поднят при инициализации библиотеки (по умолчанию), `false` - только в момент вызова метода `EDNAPushX.registerForRemoteNotification()`
</td></tr>
</table>
<table>
<tr><td>
<b>.login</b>
</td></tr>
<tr><td>

```swift
EDNAPushX.login(
  userIdType:EDNAPushXUserIdType, 
  userId:String
  )
```
</td></tr>
<tr><td>

Метод автоматической регистрации получателей в сервисе edna. Должен быть вызван после авторизации пользователя в приложении
</td></tr>
<tr><td>

Параметры:
- `userIdType` – тип идентификатора получателя, задаётся перечислением `EDNAPushXUserIdType`
- `userId` – идентификатор получателя
</td></tr>
</table>
<table>
<tr><td>
<b>.logout</b>
</td></tr>
<tr><td>

```swift
EDNAPushX.logout() 
```
</td></tr>
<tr><td>

Метод отмены автоматической регистрации получателя в сервисе edna. Должен быть вызван при деавторизации пользователя в приложении
</td></tr>
</table>
<table>
<tr><td>
<b>.setNotificationDeviceToken</b>
</td></tr>
<tr><td>

```swift
EDNAPushX.setNotificationDeviceToken(
  deviceToken: Data
  )
```
</td></tr>
<tr><td>

Метод предназначен для передачи системного события успешной регистрации на показ уведомлений в библиотеку. Должен быть вызван в рамках метода `application(_:didRegisterForRemoteNotificationsWithDeviceToken:)`
</td></tr>
<tr><td>

Параметры:
- `deviceToken` – токен для приложения, полученный в `application(_:didRegisterForRemoteNotificationsWithDeviceToken:)`
</td></tr>
</table>
<table>
<tr><td>
<b>.didReceiveRemoteNotification</b>
</td></tr>
<tr><td>

```swift
EDNAPushX.didReceiveRemoteNotification(
  userInfo:[AnyHashable : Any], 
  fetchCompletionHandler:(UIBackgroundFetchResult) -> Void
  )
```
</td></tr>
<tr><td>

Метод предназначен для передачи в библиотеку системного события получения удаленного push-сообщения. Должен бытиь вызван в рамках метода `application(_:didReceiveRemoteNotification:fetchCompletionHandler:)`
</td></tr>
<tr><td>

Параметры:
- `userIdType` – тип идентификатора получателя, задаётся перечислением `EDNAPushXUserIdType`
- `userId` – идентификатор получателя
</td></tr>
</table>
<table>
<tr><td>
<b>.setOnPushReceived</b>
</td></tr>
<tr><td>

```swift
EDNAPushX.setOnPushReceived(
  block:(EDNAPushData) -> Void
  ) 
```
</td></tr>
<tr><td>

Метод для передачи замыкания, вызываемого при получении приложением уведомления. Должен быть вызван до метода инициализации библиотеки.
</td></tr>
<tr><td>

Параметры:
- `block:(EDNAPushData) -> Void ` – замыкание выполняемое библиотекой при получении уведомления. В замыкание будет передана структура EDNAPushData которая содержит подготовленные данные полученного сообщения
</td></tr>
</table>
<table>
<tr><td>
<b>.setOnPushAction</b>
</td></tr>
<tr><td>

```swift
EDNAPushX.setOnPushAction(
  block:(EDNAPushXAction) -> Void
  )
```
</td></tr>
<tr><td>

Метод для передачи замыкания, вызываемого при переходе пользователя в приложение по уведомлению или кнопке в уведомлении. Предназначен для перевода пользователя на необходимый экран приложения. Должен быть вызван до метода инициализации библиотеки
</td></tr>
<tr><td>

Параметры:
- `block:(ENDAPushXAction) -> Void` – замыкание выполняемое библиотекой при переходе пользователя в приложение по уведомлению или кнопке в уведомлении. В замыкание будет передана структура ENDAPushXAction, которая содержит информацию о взаимодействии пользователя с уведомлением
</td></tr>
</table>
<table>
<tr><td>
<b>.registerForRemoteNotification</b>
</td></tr>
<tr><td>

```swift
EDNAPushX.registerForRemoteNotification()
```
</td></tr>
<tr><td>

Метод регистрации приложения на получение push-уведомлений. Используется, если при инициализации не была разрешена автоматическая регистрация библиотеки - `["auto_register": false]`. В таком случае, диалог запроса разрешения на показ уведомлений будет поднят только при вызове данного метода. При установке настройке по умолчанию - `["auto_register": true]` регистрация на получение push-уведомлений произойдёт автоматически, вызов метода не приведёт к повторному поднятию диалогового окна.
</td></tr>
</table>
<table>
<tr><td>
<b>.setDidRegister</b>
</td></tr>
<tr><td>

```swift
EDNAPushX.setDidRegister(
  block:(EDNAPushXDeviceInfo) -> Void
  )
```
</td></tr>
<tr><td>

Метод для передачи замыкания, вызываемого при запуске приложения или при изменении значений идентификаторов мобильного устройства. Предназначен для передачи приложению данных необходимых для ручной регистрации. Должен быть вызван до метода инициализации библиотеки
</td></tr>
<tr><td>

Параметры:
- `block:(EDNAPushXDeviceInfo) -> Void` – замыкание выполняемое библиотекой при запуске приложения или при изменении значений идентификаторов мобильного устройства. В замыкание будет передана структура EDNAPushXDeviceInfo с актуальными идентификаторами приложения
</td></tr>
</table>
<table>
<tr><td>
<b>.libVersion</b>
</td></tr>
<tr><td>

```swift
EDNAPushX.libVersion() -> String
```
</td></tr>
<tr><td>

Метод возвращает версию используемой библиотеки в строковом виде
</td></tr>
</table>