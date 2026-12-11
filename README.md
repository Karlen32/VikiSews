# VikiSews — UI-автотесты и нагрузка

Автотесты интернет-магазина выкроек и онлайн-курсов VikiSews. Коммерческий проект: тесты писал в ILAR, пока команда сопровождала сайт.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Allure](https://img.shields.io/badge/Allure-FF6B00?style=flat-square)
![Locust](https://img.shields.io/badge/Locust-2E7D32?style=flat-square)

## Что покрыто

- **Каталог и корзина:** добавление товара из карточки и модального окна, смена размера, покупка в один клик, оформление через попап
- **Оплата:** оплата неоплаченного заказа, оплата бонусами, подарочные сертификаты (себе и другу)
- **Личный кабинет:** личные данные, смена пароля, история заказов, «Мои выкройки» (поиск, категории, фильтр и смена статуса), примеры работ
- **Курсы и блог:** страница курсов, курсы в корзине и избранном, детальные страницы блога и примеров работ
- **Акции:** колесо фортуны, бонусная программа
- **Авторизация:** логин и логаут, вход по сохранённым cookies

Нагрузочные сценарии на **Locust**: открытие страницы заказов и розыгрыш колеса фортуны под авторизованными пользователями.

## Структура

```
pages/      Page Object: методы действий и проверок
locators/   локаторы по страницам
tests/      UI-тесты
data/       тестовые данные и тексты
urls/       адреса страниц
utils/      конфиг, загрузка учётных данных из .env, безопасные действия
locust/     нагрузочные сценарии
conftest.py фикстуры: драйвер Chrome/Firefox, авторизованная сессия, выбор товара
```

## Запуск

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # заполнить EMAIL и PASSWORD тестового пользователя

pytest tests/                       # Chrome по умолчанию
pytest tests/ --browser=firefox     # Firefox
pytest tests/ --alluredir=allure-results && allure serve allure-results
```

Нагрузка:

```bash
locust -f locust/locustfile.py
```

> Сайт передан заказчику, доступов к стендам больше нет: репозиторий показывает подход и код, прогнать тесты сейчас нельзя.
