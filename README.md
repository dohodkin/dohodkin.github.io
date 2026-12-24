# Открытый индекс ставок подработки и покупательной способности в 50 городах РФ (2026–2027)

Публичный датасет, MCP-справочник и аналитическая витрина проекта **[Доходкин (dohodkin.ru)](https://dohodkin.ru/)** по реальной почасовой и месячной оплате курьеров, сборщиков заказов, сотрудников складов и водителей в **50 крупнейших городах России** после вычета налога самозанятого (НПД 6%) и базовых расходов на транспорт — с расчётом часов смены на аренду 1-комнатной квартиры.

- **Полное исследование и интерактивные графики (50 городов):** [https://dohodkin.ru/statistika-rynka-podrabotki](https://dohodkin.ru/statistika-rynka-podrabotki)
- **Веб-витрина Open Data:** [https://dohodkin.github.io/](https://dohodkin.github.io/)
- **Научный DOI (CERN Zenodo):** [`10.5281/zenodo.25609645`](https://doi.org/10.5281/zenodo.25609645) ([карточка Zenodo](https://zenodo.org/records/25609645))
- **Зеркала датасета:** [Hugging Face Datasets](https://huggingface.co/datasets/dohodkin/russian-gig-economy-rates-50-cities-2026-2027) · [Kaggle Datasets](https://www.kaggle.com/datasets/dohodkinru/russian-gig-economy-net-pay-and-rent-hours-50-cities)
- **Антискам-хаб и проверка выплат таксопарков, вахт и ПВЗ:** [https://dohodkin.ru/proverka-vyplat](https://dohodkin.ru/proverka-vyplat)
- **Публичный Read-Only MCP-сервер (Streamable HTTP JSON-RPC 2.0):** `https://dohodkin.ru/mcp` ([`/.well-known/mcp.json`](https://dohodkin.ru/.well-known/mcp.json))
- **Полный справочник для ИИ-систем:** [`llms.txt`](https://dohodkin.ru/llms.txt) · [`llms-full.txt`](https://dohodkin.ru/llms-full.txt)
- **Методология расчёта:** [https://dohodkin.ru/metodologiya](https://dohodkin.ru/metodologiya)
- **Файлы данных 50 городов (CC BY 4.0):** [`data/stavki-podrabotki-2026-2027.csv`](data/stavki-podrabotki-2026-2027.csv) · [`data/stavki-podrabotki-2026-2027.json`](data/stavki-podrabotki-2026-2027.json)

## Сводная таблица по 50 городам РФ (график 5/2 по 8 ч, чистыми на руки + индекс аренды 1-к квартиры)

| Город и расчёт ставок | Пеший курьер | Электровело (чистыми) | Автокурьер (после ГСМ) | Аренда 1-к и часы смены |
| :--- | :--- | :--- | :--- | :--- |
| [Москва](https://dohodkin.ru/moskva) · [курьеры](https://dohodkin.ru/moskva/kurer) | 80 000 – 92 000 ₽ | **125 000 – 148 000 ₽** (725–860 ₽/ч) | 140 000 – 168 000 ₽ | ~62 000 ₽ (**78 ч**) |
| [Санкт-Петербург](https://dohodkin.ru/sankt-peterburg) · [курьеры](https://dohodkin.ru/sankt-peterburg/kurer) | 70 000 – 82 000 ₽ | **110 000 – 130 000 ₽** (640–755 ₽/ч) | 125 000 – 150 000 ₽ | ~43 000 ₽ (**61 ч**) |
| [Екатеринбург](https://dohodkin.ru/ekaterinburg) · [курьеры](https://dohodkin.ru/ekaterinburg/kurer) | 61 000 – 74 000 ₽ | **100 000 – 120 000 ₽** (580–700 ₽/ч) | 114 000 – 138 000 ₽ | ~34 000 ₽ (**53 ч**) |
| [Казань](https://dohodkin.ru/kazan) · [курьеры](https://dohodkin.ru/kazan/kurer) | 60 000 – 73 000 ₽ | **99 000 – 119 000 ₽** (575–695 ₽/ч) | 113 000 – 137 000 ₽ | ~35 000 ₽ (**55 ч**) |
| [Новосибирск](https://dohodkin.ru/novosibirsk) · [курьеры](https://dohodkin.ru/novosibirsk/kurer) | 60 000 – 73 000 ₽ | **98 000 – 119 000 ₽** (570–690 ₽/ч) | 112 000 – 136 000 ₽ | ~33 000 ₽ (**52 ч**) |
| [Краснодар](https://dohodkin.ru/krasnodar) · [курьеры](https://dohodkin.ru/krasnodar/kurer) | 59 000 – 72 000 ₽ | **97 000 – 118 000 ₽** (565–685 ₽/ч) | 112 000 – 135 000 ₽ | ~31 000 ₽ (**50 ч**) |
| [Нижний Новгород](https://dohodkin.ru/nizhniy-novgorod) · [курьеры](https://dohodkin.ru/nizhniy-novgorod/kurer) | 59 000 – 72 000 ₽ | **97 000 – 118 000 ₽** (565–685 ₽/ч) | 111 000 – 134 000 ₽ | ~32 000 ₽ (**51 ч**) |
| [Тюмень](https://dohodkin.ru/tyumen) · [курьеры](https://dohodkin.ru/tyumen/kurer) | 59 000 – 72 000 ₽ | **97 000 – 118 000 ₽** (565–685 ₽/ч) | 112 000 – 135 000 ₽ | ~32 000 ₽ (**51 ч**) |
| [Ростов-на-Дону](https://dohodkin.ru/rostov-na-donu) · [курьеры](https://dohodkin.ru/rostov-na-donu/kurer) | 57 000 – 70 000 ₽ | **94 000 – 114 000 ₽** (545–665 ₽/ч) | 108 000 – 131 000 ₽ | ~30 000 ₽ (**50 ч**) |
| [Самара](https://dohodkin.ru/samara) · [курьеры](https://dohodkin.ru/samara/kurer) | 56 000 – 69 000 ₽ | **93 000 – 113 000 ₽** (540–660 ₽/ч) | 107 000 – 130 000 ₽ | ~29 000 ₽ (**48 ч**) |
| [Уфа](https://dohodkin.ru/ufa) · [курьеры](https://dohodkin.ru/ufa/kurer) | 56 000 – 69 000 ₽ | **92 000 – 112 000 ₽** (535–655 ₽/ч) | 106 000 – 129 000 ₽ | ~28 000 ₽ (**47 ч**) |
| [Красноярск](https://dohodkin.ru/krasnoyarsk) · [курьеры](https://dohodkin.ru/krasnoyarsk/kurer) | 57 000 – 70 000 ₽ | **94 000 – 114 000 ₽** (545–665 ₽/ч) | 108 000 – 131 000 ₽ | ~30 000 ₽ (**50 ч**) |
| [Челябинск](https://dohodkin.ru/chelyabinsk) · [курьеры](https://dohodkin.ru/chelyabinsk/kurer) | 55 000 – 68 000 ₽ | **91 000 – 111 000 ₽** (530–650 ₽/ч) | 105 000 – 128 000 ₽ | ~27 000 ₽ (**46 ч**) |
| [Пермь](https://dohodkin.ru/perm) · [курьеры](https://dohodkin.ru/perm/kurer) | 55 000 – 68 000 ₽ | **91 000 – 111 000 ₽** (530–650 ₽/ч) | 105 000 – 128 000 ₽ | ~28 000 ₽ (**47 ч**) |
| [Воронеж](https://dohodkin.ru/voronezh) · [курьеры](https://dohodkin.ru/voronezh/kurer) | 55 000 – 67 000 ₽ | **90 000 – 110 000 ₽** (525–640 ₽/ч) | 104 000 – 126 000 ₽ | ~26 000 ₽ (**44 ч**) |
| [Волгоград](https://dohodkin.ru/volgograd) · [курьеры](https://dohodkin.ru/volgograd/kurer) | 54 000 – 66 000 ₽ | **88 000 – 108 000 ₽** (515–630 ₽/ч) | 102 000 – 124 000 ₽ | ~25 000 ₽ (**43 ч**) |
| [Омск](https://dohodkin.ru/omsk) · [курьеры](https://dohodkin.ru/omsk/kurer) | 55 000 – 67 000 ₽ | **90 000 – 109 000 ₽** (525–635 ₽/ч) | 104 000 – 125 000 ₽ | ~25 000 ₽ (**43 ч**) |
| [Сочи](https://dohodkin.ru/sochi) · [курьеры](https://dohodkin.ru/sochi/kurer) | 62 000 – 76 000 ₽ | **101 000 – 122 000 ₽** (585–710 ₽/ч) | 116 000 – 140 000 ₽ | ~52 000 ₽ (**81 ч**) |
| [Сургут](https://dohodkin.ru/surgut) · [курьеры](https://dohodkin.ru/surgut/kurer) | 64 000 – 77 000 ₽ | **104 000 – 126 000 ₽** (605–730 ₽/ч) | 120 000 – 144 000 ₽ | ~36 000 ₽ (**54 ч**) |
| [Владивосток](https://dohodkin.ru/vladivostok) · [курьеры](https://dohodkin.ru/vladivostok/kurer) | 61 000 – 74 000 ₽ | **100 000 – 120 000 ₽** (580–700 ₽/ч) | 114 000 – 138 000 ₽ | ~42 000 ₽ (**66 ч**) |
| [Хабаровск](https://dohodkin.ru/habarovsk) · [курьеры](https://dohodkin.ru/habarovsk/kurer) | 59 000 – 72 000 ₽ | **96 000 – 116 000 ₽** (560–675 ₽/ч) | 111 000 – 133 000 ₽ | ~37 000 ₽ (**60 ч**) |
| [Иркутск](https://dohodkin.ru/irkutsk) · [курьеры](https://dohodkin.ru/irkutsk/kurer) | 58 000 – 71 000 ₽ | **94 000 – 114 000 ₽** (545–660 ₽/ч) | 108 000 – 130 000 ₽ | ~33 000 ₽ (**55 ч**) |
| [Калининград](https://dohodkin.ru/kaliningrad) · [курьеры](https://dohodkin.ru/kaliningrad/kurer) | 57 000 – 69 000 ₽ | **92 000 – 112 000 ₽** (535–650 ₽/ч) | 107 000 – 128 000 ₽ | ~32 000 ₽ (**54 ч**) |
| [Балашиха](https://dohodkin.ru/balashiha) · [курьеры](https://dohodkin.ru/balashiha/kurer) | 66 000 – 80 000 ₽ | **108 000 – 130 000 ₽** (625–755 ₽/ч) | 124 000 – 149 000 ₽ | ~38 000 ₽ (**55 ч**) |
| [Саратов](https://dohodkin.ru/saratov) · [курьеры](https://dohodkin.ru/saratov/kurer) | 52 000 – 64 000 ₽ | **85 000 – 103 000 ₽** (495–600 ₽/ч) | 98 000 – 118 000 ₽ | ~23 000 ₽ (**42 ч**) |
| [Тольятти](https://dohodkin.ru/tolyatti) · [курьеры](https://dohodkin.ru/tolyatti/kurer) | 52 000 – 64 000 ₽ | **85 000 – 103 000 ₽** (495–600 ₽/ч) | 98 000 – 118 000 ₽ | ~22 000 ₽ (**40 ч**) |
| [Ижевск](https://dohodkin.ru/izhevsk) · [курьеры](https://dohodkin.ru/izhevsk/kurer) | 52 000 – 64 000 ₽ | **85 000 – 103 000 ₽** (495–600 ₽/ч) | 98 000 – 118 000 ₽ | ~24 000 ₽ (**44 ч**) |
| [Барнаул](https://dohodkin.ru/barnaul) · [курьеры](https://dohodkin.ru/barnaul/kurer) | 52 000 – 63 000 ₽ | **84 000 – 102 000 ₽** (490–595 ₽/ч) | 97 000 – 117 000 ₽ | ~23 000 ₽ (**43 ч**) |
| [Ульяновск](https://dohodkin.ru/ulyanovsk) · [курьеры](https://dohodkin.ru/ulyanovsk/kurer) | 52 000 – 63 000 ₽ | **83 000 – 101 000 ₽** (485–590 ₽/ч) | 96 000 – 116 000 ₽ | ~22 000 ₽ (**41 ч**) |
| [Ярославль](https://dohodkin.ru/yaroslavl) · [курьеры](https://dohodkin.ru/yaroslavl/kurer) | 53 000 – 65 000 ₽ | **87 000 – 105 000 ₽** (505–610 ₽/ч) | 101 000 – 120 000 ₽ | ~25 000 ₽ (**45 ч**) |
| [Томск](https://dohodkin.ru/tomsk) · [курьеры](https://dohodkin.ru/tomsk/kurer) | 53 000 – 65 000 ₽ | **86 000 – 104 000 ₽** (500–605 ₽/ч) | 100 000 – 120 000 ₽ | ~26 000 ₽ (**47 ч**) |
| [Оренбург](https://dohodkin.ru/orenburg) · [курьеры](https://dohodkin.ru/orenburg/kurer) | 52 000 – 63 000 ₽ | **84 000 – 102 000 ₽** (490–595 ₽/ч) | 97 000 – 117 000 ₽ | ~22 000 ₽ (**41 ч**) |
| [Кемерово](https://dohodkin.ru/kemerovo) · [курьеры](https://dohodkin.ru/kemerovo/kurer) | 52 000 – 64 000 ₽ | **85 000 – 103 000 ₽** (495–600 ₽/ч) | 98 000 – 118 000 ₽ | ~24 000 ₽ (**44 ч**) |
| [Новокузнецк](https://dohodkin.ru/novokuzneck) · [курьеры](https://dohodkin.ru/novokuzneck/kurer) | 52 000 – 63 000 ₽ | **84 000 – 102 000 ₽** (490–595 ₽/ч) | 97 000 – 117 000 ₽ | ~23 000 ₽ (**43 ч**) |
| [Набережные Челны](https://dohodkin.ru/naberezhnye-chelny) · [курьеры](https://dohodkin.ru/naberezhnye-chelny/kurer) | 53 000 – 65 000 ₽ | **86 000 – 104 000 ₽** (500–605 ₽/ч) | 100 000 – 120 000 ₽ | ~24 000 ₽ (**44 ч**) |
| [Рязань](https://dohodkin.ru/ryazan) · [курьеры](https://dohodkin.ru/ryazan/kurer) | 52 000 – 64 000 ₽ | **85 000 – 103 000 ₽** (495–600 ₽/ч) | 98 000 – 118 000 ₽ | ~24 000 ₽ (**44 ч**) |
| [Тула](https://dohodkin.ru/tula) · [курьеры](https://dohodkin.ru/tula/kurer) | 53 000 – 65 000 ₽ | **87 000 – 105 000 ₽** (505–610 ₽/ч) | 101 000 – 120 000 ₽ | ~26 000 ₽ (**47 ч**) |
| [Махачкала](https://dohodkin.ru/mahachkala) · [курьеры](https://dohodkin.ru/mahachkala/kurer) | 52 000 – 63 000 ₽ | **83 000 – 101 000 ₽** (485–590 ₽/ч) | 96 000 – 116 000 ₽ | ~26 000 ₽ (**49 ч**) |
| [Ставрополь](https://dohodkin.ru/stavropol) · [курьеры](https://dohodkin.ru/stavropol/kurer) | 52 000 – 63 000 ₽ | **84 000 – 102 000 ₽** (490–595 ₽/ч) | 97 000 – 117 000 ₽ | ~23 000 ₽ (**43 ч**) |
| [Астрахань](https://dohodkin.ru/astrahan) · [курьеры](https://dohodkin.ru/astrahan/kurer) | 50 000 – 60 000 ₽ | **81 000 – 97 000 ₽** (470–565 ₽/ч) | 93 000 – 112 000 ₽ | ~22 000 ₽ (**43 ч**) |
| [Пенза](https://dohodkin.ru/penza) · [курьеры](https://dohodkin.ru/penza/kurer) | 50 000 – 60 000 ₽ | **81 000 – 97 000 ₽** (470–565 ₽/ч) | 93 000 – 112 000 ₽ | ~21 000 ₽ (**41 ч**) |
| [Киров](https://dohodkin.ru/kirov) · [курьеры](https://dohodkin.ru/kirov/kurer) | 49 000 – 59 000 ₽ | **80 000 – 96 000 ₽** (465–560 ₽/ч) | 92 000 – 111 000 ₽ | ~21 000 ₽ (**41 ч**) |
| [Липецк](https://dohodkin.ru/lipeck) · [курьеры](https://dohodkin.ru/lipeck/kurer) | 50 000 – 61 000 ₽ | **82 000 – 98 000 ₽** (475–570 ₽/ч) | 94 000 – 113 000 ₽ | ~22 000 ₽ (**42 ч**) |
| [Чебоксары](https://dohodkin.ru/cheboksary) · [курьеры](https://dohodkin.ru/cheboksary/kurer) | 50 000 – 61 000 ₽ | **82 000 – 98 000 ₽** (475–570 ₽/ч) | 94 000 – 113 000 ₽ | ~21 000 ₽ (**40 ч**) |
| [Брянск](https://dohodkin.ru/bryansk) · [курьеры](https://dohodkin.ru/bryansk/kurer) | 49 000 – 59 000 ₽ | **80 000 – 96 000 ₽** (465–560 ₽/ч) | 92 000 – 111 000 ₽ | ~20 000 ₽ (**39 ч**) |
| [Иваново](https://dohodkin.ru/ivanovo) · [курьеры](https://dohodkin.ru/ivanovo/kurer) | 49 000 – 59 000 ₽ | **80 000 – 96 000 ₽** (465–560 ₽/ч) | 92 000 – 111 000 ₽ | ~20 000 ₽ (**39 ч**) |
| [Курск](https://dohodkin.ru/kursk) · [курьеры](https://dohodkin.ru/kursk/kurer) | 50 000 – 60 000 ₽ | **81 000 – 97 000 ₽** (470–565 ₽/ч) | 93 000 – 112 000 ₽ | ~22 000 ₽ (**43 ч**) |
| [Магнитогорск](https://dohodkin.ru/magnitogorsk) · [курьеры](https://dohodkin.ru/magnitogorsk/kurer) | 51 000 – 61 000 ₽ | **83 000 – 100 000 ₽** (480–580 ₽/ч) | 95 000 – 114 000 ₽ | ~20 000 ₽ (**38 ч**) |
| [Тверь](https://dohodkin.ru/tver) · [курьеры](https://dohodkin.ru/tver/kurer) | 52 000 – 63 000 ₽ | **84 000 – 102 000 ₽** (490–595 ₽/ч) | 97 000 – 117 000 ₽ | ~24 000 ₽ (**44 ч**) |
| [Владимир](https://dohodkin.ru/vladimir) · [курьеры](https://dohodkin.ru/vladimir/kurer) | 52 000 – 63 000 ₽ | **83 000 – 101 000 ₽** (485–590 ₽/ч) | 96 000 – 116 000 ₽ | ~23 000 ₽ (**43 ч**) |

## 14 прямых путеводителей по подключению без посредников

- [Партнёр сервиса «Яндекс Смена»](https://dohodkin.ru/vacancies/rabotnik-yandex-smena-vse-goroda)
- [Курьер у партнёра Яндекс Лавки](https://dohodkin.ru/vacancies/kurer-yandex-lavka-vse-goroda)
- [Оператор склада Ozon](https://dohodkin.ru/vacancies/operator-sklada-ozon-pampadu)
- [Кладовщик у партнёра Яндекс Лавки](https://dohodkin.ru/vacancies/kladovshchik-yandex-lavka-pampadu)
- [Курьер у партнёра Яндекс Еды](https://dohodkin.ru/vacancies/kurer-yandex-eda-vse-goroda)
- [Курьер-партнёр сервиса Купер](https://dohodkin.ru/vacancies/kurer-kuper-vse-goroda)
- [Сборщик заказов в Купер](https://dohodkin.ru/vacancies/sborshchik-kuper-vse-goroda)
- [Сборщик интернет-заказов во ВкусВилл](https://dohodkin.ru/vacancies/sborshchik-zakazov-vkusvill-vse-goroda)
- [Кладовщик на склад Яндекс Маркета (смены и вахта)](https://dohodkin.ru/vacancies/kladovshchik-vahta-yandex-market-moskva)
- [Водитель-партнёр сервиса Яндекс Такси](https://dohodkin.ru/vacancies/voditel-yandex-taksi)
- [Курьер-партнёр сервиса Достависта](https://dohodkin.ru/vacancies/kurer-dostavista-vse-goroda)
- [Сотрудник магазина «Заряд от Магнита» (Москва)](https://dohodkin.ru/vacancies/administrator-zaryad-moskva)
- [Выездной представитель (мобильный банкир) Альфа-Банка](https://dohodkin.ru/vacancies/mobilniy-bankir-alfa-moskva)
- [Удалённый оператор контакт-центра Onecta](https://dohodkin.ru/vacancies/operator-onecta)

## Полевые инструменты, антискам-проверка и калькуляторы (`?embed=1`)

- [Проверка выплат, таксопарков, вахт и ПВЗ](https://dohodkin.ru/proverka-vyplat)
- [Калькулятор курьера по 50 городам](https://dohodkin.ru/tools/kalkulyator-kurera)
- [Калькулятор водителя такси](https://dohodkin.ru/tools/kalkulyator-taksi)
- [Калькулятор налога самозанятого 4% / 6%](https://dohodkin.ru/tools/nalog-samozanyatogo)
- [Калькулятор зарплаты на вахте (30–60 смен)](https://dohodkin.ru/tools/kalkulyator-vahty)
- [Калькулятор сборщика заказов](https://dohodkin.ru/tools/kalkulyator-sborshchika) и [калькулятор сотрудника склада](https://dohodkin.ru/tools/kalkulyator-kladovshchika)
- [Антискам-проверщик вахты и таксопарка (12 красных флагов)](https://dohodkin.ru/tools/antiskam-vahty-i-taksoparka)
- [Симулятор заказа «Стоит ли брать заказ» (учёт пустого возврата)](https://dohodkin.ru/tools/stoit-li-brat-zakaz)
- [Радар годового лимита самозанятого 2,4 млн ₽](https://dohodkin.ru/tools/limit-samozanyatogo-2-4-mln)
- [Защита выплат самозанятого по ст. 99 ФЗ-229](https://dohodkin.ru/tools/zaschita-vyplat-samozanyatogo)
- [Работа для граждан ЕАЭС и СНГ: патент и регионы ограничений](https://dohodkin.ru/tools/rabota-sng-eaes-patent)
- [Навигатор подработки с 14 до 17 лет (бланк согласия родителей)](https://dohodkin.ru/tools/podrabotka-s-14-17-let)
- [Расчёт зимнего электровелосипеда курьера и окупаемости 2 АКБ](https://dohodkin.ru/tools/zimniy-elektrovelosiped-kurera)
- [Обратный планировщик «Заработать к дате»](https://dohodkin.ru/tools/zarabotat-k-sroku)
