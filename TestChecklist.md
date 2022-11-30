# Чек лист для тестирования основного функционала
Обычно делается при каждом релизе или при обновлении зависимостей типа WordPress/WooCommerce.


# Сброс


# Тест на демо сайта - DoD - смок тесты
тут https://wmstst.wpcraft.ru/wp-admin/

## удаляем все данные

### отключаем плагин WooMS 
- отключаем все базовые опции (так чтобы работали только базовые продукты без остатков) 
  - тут https://wooms.wpcraft.ru/wp-admin/admin.php?page=mss-settings
  - оставляем только опцию Использование UUID
- отключаем плагин WooMS тут https://wooms.wpcraft.ru/wp-admin/plugins.php
- удаляем все данные тут https://wooms.wpcraft.ru/wp-admin/admin.php?page=premmerce-dev-toolsclean_database 

### активация плагина
- включаем базовый плагин снова
- делаем синк только базовых продуктов
- смотрим лог на предмет ошибок https://wooms.wpcraft.ru/wp-admin/admin.php?page=wc-status&tab=logs

### включаем опции по очереди
- сначала остатки - синк - проверка что остатки появились
- затем включаем вариации - снова синк - проверяем что вариации появились

# релиз
- обновить метки тестов по версиям WP, WooCommerce & PHP
- слить весь код в мастер ветки
- поставить метку и прописать чейнджлог https://github.com/wpcraft-ru/wooms/releases
- опубиковать на wp org и wpcraft.ru


# Тест обновлений и базовой версии
- тут https://wooms-free-test.bizio.site/wp-admin/admin.php?page=moysklad
- очистка
- перезапуск синка


# Релиз
Если все ок 
- делаем релиз https://github.com/wpcraft-ru/wooms/releases
- пушим релиз базы в SVN WP


# Проверка кода на локальном сервере перед тестами

- Деактивировать оба плагина
- Удалить все данные 
  * о товарах https://wooms.local/wp-admin/edit.php?post_type=product
  * о заказах https://wooms.local/wp-admin/edit.php?post_type=shop_order

- Выключить все опции и включить только базовые
- Добиваемся синхронизации всего каталога продуктов
- Проверяем наличие картинок
- Постепенно активируем доп опции
- Проверяем наличие вариаций
- Проверяем работу заказов на передачу в МойСклад
- Проверка debug log
