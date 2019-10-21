Станет доступен для всех в сентябре
Основной функционал - сохранение построек игрока при необходимости, освобождение лимитов на сервере для постройки дальнейшего флота и т.д.
Лимит на размер гаража практически отсутствует (ограничен объемом жесткого диска сервера)

Владелец и строитель постройки должен быть один, гараж это личная функция, не для фракции.

При вставке проверяются лимиты, в случае превышения будет сообщение с соответствующим текстом, вам необходимо удалить лишние блоки либо убрать лишние гриды в гараж.
К сожалению конкретные типы блоков превысивших лимит не указываются.
Команды:
!garage - Вывести список кораблей в гараже.
!savegrid название - Сохранить постройку в гараж (взять в кавычки если в названии пробел). Использование в качестве названия цифр крайне не желательно.
Не далее 100м от игрока, нет врагов в радиусе 5 000м.
!loadgrid номер - Загрузить корабль из гаража. в качестве номера используется порядковый номер в списке.
Спавн в радиусе от 100 до 200м от игрока.
Вызов команды с опирацией над гридом вешает КД, в том числе и при неудачной операции, в противном случае сервер можно положить этими командами, они ресурсоемки.
Не использовать команду на планетах, в астероидах и прочих местах где можно поймать  ускорение от гравитации, с высочайшей вероятностью при спавне грид разобьется.
Обнуление задержки на выполнение команды рестартом сервера, введена для ограничения запросов от игроков и нагрузки на сервер.
Гараж привязан к стим аккаунту игрока.
## Torch plugin for in-game garage.
### Plugin release date: 01.09.19

### Features
* Save player ships to the folder on server. 
* Load player ships to the folder on server. (spawn around player, dont support gravity spawn) 
* Show aviable ships list.

### Commands
* !garage                     -> show grid list.
* !loadgrid "number in list" -> load grid from list.
* !savegrid "grid_name"        -> save grid to garage.

### Details
* All commands have configurable cooldowns.
* When load/save plugin check available limits.
* For save player must be builder/owner 80% of blocks.
* When load build-by/ownership will be transferred to player.
* This plugin can be used for transfer ships between servers! if u use shared folder!
* If player not joined X days grids will auto move to garage!
### Cost
40 euro once.

### Install 
u need create folder, and set path in plugin cfg

###My other plugins: [тык](https://github.com/foogs/FoogsProjects/wiki/Home)
### Pics
![imgherelol](http://g "Main pic")