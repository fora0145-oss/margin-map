# Margin Map

**How much can I spend on ads before a sale stops paying for itself?**

Margin Map compares unit profit, margin, return on purchase cost and break-even price across products. Open **index.html** in a browser. No installation, account, network access or external libraries are required. The interface is in Russian.

### Project history

**10 December 2026 · Private prototype.** I built a product comparison table for my marketplace work. It put estimated costs, selling prices and profit per sale side by side. I shared the table privately with colleagues and friends, who used it before the project was on GitHub. They asked for a more interactive heatmap, so we worked on making it easier to explore different scenarios.

**First public version · Margin Map.** The original table used a fixed expense estimate. In this new, AI-assisted implementation, sellers can change commission, advertising and tax rates independently and see how each change affects profit, ROI and break-even price. All examples are fictional. The calculator does not connect to seller accounts or save entered data.

The early use described here refers to the private table, not GitHub downloads. The original business records remain private.

### Try it in 30 seconds

Keep the sample lamp at a selling price of 2,500, purchase cost of 800 and other costs of 200. With a 20% commission and a 6% tax assumption, change the advertising rate:

| Ad spend / sales | Profit per unit | Margin | ROI on purchase cost |
| ---: | ---: | ---: | ---: |
| 8% | 650 | 26% | 81.25% |
| 34% | 0 | 0% | 0% |
| 40% | −150 | −6% | −18.75% |

Rates apply to every row, using the seller price before platform-funded discounts. Include shipping, packaging and expected returns in other costs per sale. This is a scenario model, not a financial statement.

### Contributing

Please open an issue with synthetic inputs, expected output and actual output. Never post account exports or credentials. For formula changes, check the three examples above, zero purchase cost (ROI unavailable), and total fees of 100% (no break-even price). Keep the app usable offline.

## Инструкция на русском

Калькулятор для сравнения товаров на WB, Ozon и других площадках. Это открытая версия идеи из рабочей таблицы. В примерах только вымышленные товары и условные ставки.

## Запуск

Скачайте index.html и откройте в браузере. На GitHub можно выбрать Code → Download ZIP и распаковать архив. Установка и подключение к кабинету не нужны. После перезагрузки ввод сбрасывается.

## Проверка на примере

При цене 2 500 ₽, закупке 800 ₽, прочих расходах 200 ₽ и суммарной ставке 34% остаётся 650 ₽ на единицу. Маржа 26%, ROI на закупку 81,25%, минимальная безубыточная цена 1 515,16 ₽.

- Ставки общие для всех строк. Сравнивайте товары с одинаковыми условиями.
- Введите цену продавца до скидки площадки. Комиссия, реклама и налог в модели начисляются на эту цену. Подставляйте собственные эффективные ставки.
- Прочие расходы указывайте на одну реализованную единицу. Накладные расходы учитываются только при ручном включении.
- При нулевой закупке ROI не определён. При сумме ставок от 100% цена безубыточности не выводится.

## Обратная связь

Для сообщения об ошибке откройте Issue с вымышленными числами, ожидаемым и фактическим результатом. Не прикладывайте выгрузки кабинета или персональные данные.

License: MIT.
