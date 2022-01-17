# Чек лист для тестирования основного функционала
Обычно делается при каждом релизе или при обновлении зависимостей типа WordPress/WooCommerce.


# Сброс


# Тесты на локальном сервере

- Деактивировать оба плагина
- Удалить все данные 
  * о товарах https://wooms.local/wp-admin/edit.php?post_type=product
  * о заказах https://wooms.local/wp-admin/edit.php?post_type=shop_order



## Тест базовой версии - только импорт - локально

1. Активируем базовую версию https://wooms.local/wp-admin/plugins.php
2. Добиваемся синхронизации всего каталога продуктов
3. Проверяем наличие картинок

## Тест расширенной версии - только импорт

1. Активируем расширенную версию https://wooms.local/wp-admin/plugins.php
2. Проверяем наличие вариаций
3. Проверяем работу заказов на передачу в МойСклад

# Тест на демо сайта
- отключаем все плагины https://wooms.wpcraft.ru/wp-admin/
- удаляем все данные
- включаем базовый плагин и проверка базовых опций
- включаем расширенный плагин и проверка доп опций
- смотрим лог на предмет ошибок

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
- делаем релиз XT https://github.com/uptimizt/wooms-extra/releases
- заливаем XT в https://wpcraft.ru/product/wooms-xt/
- делаем релиз базы https://github.com/wpcraft-ru/wooms/releases
- пушим релиз базы в SVN WP