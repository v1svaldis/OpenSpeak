# Протокол TeamSpeak и показ экрана

Open Speak использует клиентский протокол TeamSpeak поверх UDP для входа, состояния каналов, чата и голоса. Для показа экрана сервер TeamSpeak 6 передаёт сигнализацию между участниками, а видео идёт напрямую по WebRTC.

## Соединение

Основной цикл живёт в [`session.rs`](../core/src/session.rs). Ядро использует локальную копию [tsclientlib](../core/vendor/tsclientlib). Разрешение домена выполняется системным DNS. По умолчанию приложение подключается к UDP 9987, для другого порта используется `host:port`.

При входе tsclientlib обрабатывает цепочку лицензий сервера, включая блок типа 8 для TeamSpeak 5/6. В конфигурации клиента задан профиль `Android_3_6_0`. Дерево каналов и список участников строятся из данных, которые сервер присылает клиенту при входе и во время сессии. Патчи Open Speak добавляют отправку ключа привилегий `client_default_token`, прямое DNS-разрешение и передачу незнакомых команд как `RawCommand`.

## События JNI

Вызовы описаны в [`NativeCore.kt`](../app/src/main/java/com/v1svaldis/openspeak/core/NativeCore.kt). `nativeCommand()` принимает имя и JSON-массив пар `[[ключ, значение], …]`. `Listener.onEvent()` получает JSON-объекты с типом `t` и идентификатором подключения `seq`.

| `t` | Данные |
| --- | --- |
| `state` | `state` и `detail`. Состояния `connecting`, `connected`, `disconnected`, `failed`. |
| `model` | `server`, `welcome`, `own`, массивы `channels` и `clients`. Полный снимок модели. |
| `audio` | `talking`, `tx` и `level`. Активные собеседники, статус передачи и уровень микрофона в дБ. |
| `text`, `poke` | Отправитель и текст. В `text` также есть `mode` и `fromId`. |
| `raw` | `name` и `args`. Сырые уведомления, включая сигнализацию показа экрана. |
| `identity`, `notice` | `value` и `level` для сохранения личности, `text` для уведомлений. |

## Сигнализация показа экрана

[StreamManager](../app/src/main/java/com/v1svaldis/openspeak/stream/StreamManager.kt) реализует обмен, проверенный с TeamSpeak 6 Server `v6.0.0-beta13.1` и настольным клиентом `6.0.0-beta5.1`. Идентификатор трансляции `id` приходит с сервера. Поле `clid` указывает участника обмена.

| Действие | Команда и уведомление |
| --- | --- |
| Объявить показ | `setupstream name type=2 accessibility=1 mode=1 bitrate viewer_limit audio=0` → `notifystreamstarted` |
| Узнать о текущем показе | `requeststreaminfo clid` → `notifystreaminfo` |
| Запросить просмотр | Зритель отправляет `joinstreamrequest id clid=<ведущий> is_remove=0 msg`. Ведущий получает `notifyjoinstreamrequest`. |
| Предложить соединение | Ведущий отправляет `respondjoinstreamrequest id clid=<зритель> decision=1 offer=<SDP> msg`. Зритель получает `notifyrespondjoinstreamrequest`. |
| Обменяться ответом и ICE | `streamsignaling id clid=<собеседник> json=<сообщение>` → `notifystreamsignaling` |
| Уйти или закончить | Зритель отправляет `joinstreamrequest … is_remove=1`. Ведущий отправляет `stopstream id reason`, участники получают `notifystreamstopped`. |

Каждый объект в этом списке показывает отдельное сообщение для поля `json` в `streamsignaling`.

```json
[
  {"cmd":"answer","args":{"answer":"<SDP>"}},
  {"cmd":"offer","args":{"offer":"<SDP>"}},
  {"cmd":"iceCandidate","args":{"sdp":"candidate:...","mid":"0","mLine":0}}
]
```

[`rawcmd.rs`](../core/src/rawcmd.rs) декодирует экранирование TeamSpeak. При передаче SDP в libwebrtc `StreamManager` восстанавливает окончания строк CRLF, включая последний перенос. [FrameRepeater](../app/src/main/java/com/v1svaldis/openspeak/stream/FrameRepeater.kt) повторяет последний кадр, когда MediaProjection перестаёт выдавать новые кадры на неподвижном экране.

Для поиска прямого пути используются STUN-серверы TeamSpeak и Google. В клиенте нет TURN-ретрансляции и поддержки SFU. Голос продолжает передаваться отдельными UDP-пакетами TeamSpeak и в видеопоток не включается.
