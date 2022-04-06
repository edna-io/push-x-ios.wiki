# EDNAPushData

Структура сообщения EDNAPushData.

Предоставляется приложению в качестве входящего параметра для замыкания в методе [[EDNAPushX.setOnPushReceived|EDNAPushX]] 

<table>
<tr><td>
<b>Имя</b>
</td><td>
<b>Тип</b>
</td><td>
<b>Описание</b>
</td></tr>
<tr><td>

`userInfo`
</td><td>

`[AnyHashable : Any]`
</td><td>
Данные userInfo полученного уведомления в исходном виде
</td></tr>
<tr><td>

`messageId`
</td><td>

`String`
</td><td>
Идентификатор сообщения
</td></tr>
<tr><td>

`complexMessageId`
</td><td>

`String`
</td><td>
Полный идентификатор сообщения
</td></tr>
<tr><td>

`shortMessage`
</td><td>

`String`
</td><td>
Текст уведомления
</td></tr>
<tr><td>

`chlSentAt`
</td><td>

`Date`
</td><td>
Время отправки уведомления
</td></tr>
<tr><td>

`hasFullContent`
</td><td>

`Bool`
</td><td>
Не используется
</td></tr>
</table>

