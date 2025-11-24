# Настройки контейнера

## Чтобы запустился контейнер enablereplset без ошибок

останови все контейнеры

### Выполни:

```powershell
docker exec -it evse-mongodb-1 mongo -u admin -p admin --authenticationDatabase admin
```
После этого вы сможете выполнять:

```js
rs.status()
```

---

### ⚠️ Если `rs.initiate()` уже выполнено — не вызывайте его повторно

Попытка повторной инициализации replica set приведёт к ошибке:
```
already initialized
```

Сначала проверьте статус:
```js
rs.status()
```
- Если `"myState" : 1` → вы на PRIMARY, всё в порядке.
---


### Инициализируй replica set

```js
rs.initiate({
  _id: "rs0",
  members: [{ _id: 0, host: "ev_mongo:27017" }]
})
```

✅ Убедись, что:
- Имя хоста — **`ev_mongo`** (именно так оно задано в `extra_hosts` и в других контейнерах)

### Дождись, пока статус станет `PRIMARY`

Выполни:
```js
rs.status()
```

Жди, пока появится:
```js
"myState": 1,
"members": [ ... "stateStr": "PRIMARY" ... ]
```

(Может занять 10–30 секунд.)

### Создай пользователя `evse-admin`

Теперь можно:

```js
use admin
db.createUser({
  user: "evse-admin",
  pwd: "evse-admin-pwd",
  roles: [
    "read", "readWrite", "dbAdmin", "userAdmin", "clusterAdmin",
    "readAnyDatabase", "readWriteAnyDatabase", "userAdminAnyDatabase", "dbAdminAnyDatabase"
  ],
  passwordDigestor: "server"
})
```

✅ Теперь ошибка `not master` исчезнет.

---

## Последующие шаги

После создания `evse-admin`:

1. Создай `evse-user`:
   ```js
   use evse
   db.createUser({
     user: "evse-user",
     pwd: "evse-user-pwd",
     roles: ["readWrite"],
     passwordDigestor: "server"
   })
   ```

2. Вставь суперадмина (контент из файла):
   ```js
    002_createSuperAdmin.js
   ```

## Запустить контейнер evse-enablereplset-1

Запустить контейнер evse-enablereplset-1

3. Запусти сервер:
   ```bash
   make server-force SUBMODULES_INIT=false
   ```

4. Проверь:
   ```bash
   curl http://localhost:81/health
   ```
---
