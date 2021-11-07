# NoSQL
![nosql_schema](https://user-images.githubusercontent.com/42904441/140623748-cab379a2-09fc-47fd-ad90-b482c8a5ec41.png)

Лейблы: регион, единица измерения времени
1. groundfrost - кол-во дней, когда минимальная температура земли ниже 0 (дни)
1. hurs - средняя относительная влажность (%)
1. psl - среднее давление на уровне моря (гПа)
1. pv - среднее давление пара за месяц или год (гПа)
1. sfc_wind - средняя скорость ветра на высоте 10 м над уровнем земли (м/с)
1. snow_lying - подсчет дней, когда более 50% земли покрыто снегом в 09:00 UTC (дни)
1. sun - продолжительность солнечного света (часы)
1. rainfall - общее количество осадков (мм)
1. tas - среднесуточная температура воздуха (°C)
1. tasmax - максимальная температура воздуха (°C)
1. tasmin - минимальная температура воздуха (°C)

## Список сущностей
Сущностями выступают ключи описанные выше

# SQL
![sql_schema](https://user-images.githubusercontent.com/42904441/140624793-d7ad7bcd-e91a-4218-bbe0-4f7bd222edbc.png)

## Список сущностей
1. Regions – cущность региона включает в себя следующие атрибуты:
   * id: Tinyint – уникальный идентификатор региона(1 - 16)
   * region: Char(30) – название региона
1. Daily observations
   * day: Int unsined – индекс погодного наблюдения. Используется как уникальный идентификатор.
   * id_region: Tinyint - поле идентификатора региона
   * tasmax: Float – максимальная температура воздуха, измеренная между 09:00 UTC в день D и 09:00 UTC в день D + 1.
   * tasmin: Float – минимальная температура воздуха, измеренная между 09:00 UTC в день D-1 и 09:00 UTC в день D.
   * rainfall: Float – общее количество осадков, измеренное между 09:00 UTC в день D и 09:00 в день D + 1. 
1. Monthly observations
   * month: Smallint unsigned – количество месяцев, начиная с 1800 года. Используется как уникальный идентификатор.
   * id_region: Tinyint - поле идентификатора региона
   * tasmax: Float – средняя суточная максимальная температура воздуха за календарный месяц.
   * tasmin: Float – средняя дневная минимальная температура воздуха за календарный месяц.
   * tas: Float – среднесуточная средняя температура воздуха за календарный месяц.
   * groundfrost: Float – подсчет дней, когда минимальная температура травы ниже 0 за календарный месяц.
   * snowLying: Float – подсчет дней, когда более 50% территории покрыто снегом в 09:00 UTC за календарный месяц.
   * psl: Float – среднее часовое (или трехчасовое) среднее давление на уровне моря за календарный месяц.
   * hurs: Float – средняя почасовая (или трехчасовая) относительная влажность за календарный месяц.
   * pv: Float – cреднее почасовое (или трехчасовое) давление пара за календарный месяц.
   * sun: Float – продолжительность яркого солнечного сияния в течение месяца.
   * rainfall: Float – общее количество осадков за календарный месяц.
   * sfcWind: Float – средняя часовая скорость ветра на высоте 10 м над уровнем земли за месяц.
1. Seasonal observations
   * season: Smallint unsigned –  количество сезонов, начиная с 1800 года. Используется как уникальный идентификатор.
   * id_region: Tinyint - поле идентификатора региона
   * tasmax: Float – средняя суточная максимальная температура воздуха за сезон.
   * tasmin: Float – средняя дневная минимальная температура воздуха за сезон.
   * groundfrost: Float – подсчет дней, когда минимальная температура травы ниже 0 за сезон.
   * snowLying: Float – подсчет дней, когда более 50% территории покрыто снегом в 09:00 UTC за сезон.
   * psl: Float – среднее часовое (или трехчасовое) среднее давление на уровне моря за сезон.
   * hurs: Float – средняя почасовая (или трехчасовая) относительная влажность за сезон.
   * pv: Float – cреднее почасовое (или трехчасовое) давление пара за сезон.
   * sun: Float – продолжительность яркого солнечного сияния в течение сезона.
   * rainfall: Float – общее количество осадков за сезон.
   * sfcWind: Float – средняя часовая скорость ветра на высоте 10 м над уровнем земли за сезон.
1. Annual observations
   * year: Smallint unsigned – номер года. Используется как уникальный идентификатор.
   * id_region: Tinyint - поле идентификатора региона
   * tasmax: Float – средняя суточная максимальная температура воздуха за год.
   * tasmin: Float – средняя дневная минимальная температура воздуха за год.
   * tas: Float  – среднесуточная средняя температура воздуха за год.
   * groundfrost: Float – подсчет дней, когда минимальная температура травы ниже 0 за год.
   * snowLying: Float – подсчет дней, когда более 50% территории покрыто снегом в 09:00 UTC за год.
   * psl: Float – среднее часовое (или трехчасовое) среднее давление на уровне моря за год.
   * hurs: Float – средняя почасовая (или трехчасовая) относительная влажность за год.
   * pv: Float – cреднее почасовое (или трехчасовое) давление пара за год.
   * sun: Float – продолжительность яркого солнечного сияния в течение года.
   * rainfall: Float – общее количество осадков за календарный год.
   * sfcWind: Float – средняя часовая скорость ветра на высоте 10 м над уровнем земли за год.

# Оценка удельного объема информации, хранимой в модели
### Чистый объем
1. Данные о регионе:
    ```
    region – 30 bytes
    ```
1. Данные о погоде за год
    ```
    groundfrost - 4 bytes
    hurs - 4 bytes
    psl - 4 bytes
    pv - 4 bytes
    sfc_wind - 4 bytes
    snow_lying - 4 bytes
    sun - 4 bytes   
    rainfall - 4 bytes
    tas - 4 bytes
    tasmax - 4 bytes
    tasmin - 4 bytes
    ```
1. Данные о погоде за месяц
    ```
    groundfrost - 4 bytes
    hurs - 4 bytes
    psl - 4 bytes
    pv - 4 bytes
    sfc_wind - 4 bytes
    snow_lying - 4 bytes
    sun - 4 bytes   
    rainfall - 4 bytes
    tas - 4 bytes
    tasmax - 4 bytes
    tasmin - 4 bytes
    ```
1. Данные о погоде за сезон
    ```
    groundfrost - 4 bytes
    hurs - 4 bytes
    psl - 4 bytes
    pv - 4 bytes
    sfc_wind - 4 bytes
    snow_lying - 4 bytes
    sun - 4 bytes   
    rainfall - 4 bytes
    tasmax - 4 bytes
    tasmin - 4 bytes
    ```
1. Данные о погоде за день
    ```
    tasmax – 4 bytes
    tasmin – 4 bytes
    rainfall – 4 bytes
    ```
**Чистый объем:**
Тогда чистый объем информации будет равен 
```
(
(2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + 
(2020 - 1969) * sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying +

12 * ((2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + (2020 - 1969) *
sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying) +

4 * ((2020 - 1884) * (tasmax + tasmin) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + (2020 - 1969) * sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying) +

(12 * 365 * (2020 - 1960) + 16) * (tasmax + tasmin) + (12 * 365 * (2020 - 1891) + 32) * rainfall)

) * 16 = 70.849.344 bytes
```

## NoSQL
Фактический объем:
```
(
((2020 - 1862) * timestamp + 
(2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + 
(2020 - 1969) * sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying) +
12 * (
(2020 - 1862) * timestamp  + 
((2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + 
(2020 - 1969) * sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying)
) +
4 * (
(2020 - 1862) * timestamp  + 
((2020 - 1884) * (tasmax + tasmin) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + 
(2020 - 1969) * sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying)
) +
(((2020 - 1862) * 12 * 365 + 32) * timestamp + ((2020 - 1960) * 12 * 365 + 16) * (tasmax + tasmin) + 
((2020 - 1891) * 12 * 365 + 32) * rainfall)
) * 16 = (4446 + 53352 + 17784 + 6438952) * 16 =  115.313.856 bytes
```
Избыточность модели данных: 115 313 856 / 70 819 968 = 1.6275924304958984

Prometheus, являясь БД временных рядов, позволяет оптимизировать использование одного и того же значения на временном промежутке, используя ссылочные типы данных

БД хранит в себе timestamp (в мс), размер которого 4 байта, каждое значение в БД - float (вне зависимости от того, действительно ли мы используем числа с плавающей точкой) ([PromCon 2016](https://www.youtube.com/watch?v=HbnGSNEjhUc))

## SQL
Фактический объем:
```
(
((2020 - 1862) * (year + id_region) + 
(2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + 
(2020 - 1969) * sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying) +
12 * (
(2020 - 1862) * (month + id_region)  + 
((2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + 
(2020 - 1969) * sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying)
) +
4 * (
(2020 - 1862) * (season + id_region)  + 
((2020 - 1884) * (tasmax + tasmin) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + 
(2020 - 1969) * sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying)
) +
(((2020 - 1862) * 12 * 365 + 32) * (day + id_region) + ((2020 - 1960) * 12 * 365 + 16) * (tasmax + tasmin) + 
((2020 - 1891) * 12 * 365 + 32) * rainfall)
) * 16 = 104.230.368 bytes
```
Избыточность модели данных: 104 230 368 / 70 819 968 = 1.472489146

# Направление роста модели
## NoSQL
* По годам

    Annual observations = Y * (timestamp + tasmax + tasmin + tas + rainfall + sun + sfcWind + psl + hurs + pv + groundfrost + snowLying), где Y – количество годов 
* По месяцам

    Monthly observations = M * (timestamp + tasmax + tasmin + tas + rainfall + sun + sfcWind + psl + hurs + pv + groundfrost + snowLying), где M – количество месяцев 
* По сезонам 

    Seasonal observations = S * (timestamp + tasmax + tasmin + rainfall + sun + sfcWind + psl + hurs + pv + groundfrost + snowLying), где S – количество сезонов
* По дням

    Daily observations = D * (timestamp + tasmax + tasmin + rainfall), где D – количество дней 
* По регионам
    N * (Annual observations + Monthly observations + Seasonal observations + Daily observations)

Где 
* N – количество регионов, 
* timestamp - отметка времени,
* Annual observations – климатические наблюдения за года,
* Monthly observations – климатические наблюдения за месяца,
* Seasonal observations – климатические наблюдения за сезоны,
* Daily observations – климатические наблюдения за дни.

## SQL
* По годам

    Annual observations = Y * (year + id_region + tasmax + tasmin + tas + rainfall + sun + sfcWind + psl + hurs + pv + groundfrost + snowLying), где Y – количество годов 
* По месяцам

    Monthly observations = M * (month + id_region + tasmax + tasmin + tas + rainfall + sun + sfcWind + psl + hurs + pv + groundfrost + snowLying), где M – количество месяцев 
* По сезонам 

    Seasonal observations = S * (season + id_region + tasmax + tasmin + rainfall + sun + sfcWind + psl + hurs + pv + groundfrost + snowLying), где S – количество сезонов
* По дням

    Daily observations = D * (day + id_region + tasmax + tasmin + rainfall), где D – количество дней 
* По регионам
    N * (Annual observations + Monthly observations + Seasonal observations + Daily observations)

Где 
* N – количество регионов, 
* Annual observations – климатические наблюдения за года,
* Monthly observations – климатические наблюдения за месяца,
* Seasonal observations – климатические наблюдения за сезоны,
* Daily observations – климатические наблюдения за дни.

# Запросы
## NoSQL
Так как Prometheus предоставляет API для извлечения данных по временному промежутку, достаточно знать как извлекать все данные 

Пример получения заморозков по месяцам для Уэльса
```
api/v1/query?query=groundfrost{time_unit="month", region="Wales"}
```

Пример получения заморозков по месяцам для Уэльса в период с 2001-10-03T20:10:30.781Z по 2001-10-05T20:10:30.781Z
```
api/v1/query_range?query=groundfrost{time_unit="month", region="Wales"}&start=2001-10-03T20:10:30.781Z&end=2001-10-05T20:10:30.781Z&step=4w
```

Пример получения заморозков по месяцам для Уэльса с кол-ом таковых дней больше 10
```
api/v1/query?query='groundfrost{time_unit="month", region="Wales"}>10'
```

## SQL
Получение списка регионов
```
select region 
    from Regions;
```
Пример получения данных погодных наблюдений в период с 2001-10-03 по 2001-10-05 для Уэльса.
```
select day, tasmax, tasmin, rainfall
    from Daily observations as observ
    where date >= '${day 2001-10-03 equal day from 1880}'
              && date <= '${day 2001-10-05 equal day from 1880}'
              && id_region = (select DISTINCT Regions.id
                                from Regions
                                where Regions.region = 'Wales');
```
Пример фильтрации данных погодных наблюдений по кол-ву дней с заморазками > 10 в период с 20000 до 22220 месяца для Восточной Англии.
```
select id_region, month, groundfrost, snowLying
    from Regions, Monthly observations as observ
    where Regions.id = 2 && id_region = 2
              && month >= 20000
              && month <= 22220
              && groundfrost > 10;
```
Так как в sql индексируются уникальные поля, то запрос на извлечения данных за временной промежуток зависит только от извлечения данных с жесткого диска. Если необходимо отфильтровать данные по определенным значениям, то запрос будет работать O(n), где n длинна временного промежутка, так как каждую запись нужно будет проверить на соответствие предикату.

# Пример хранения данных
![exmpl](https://user-images.githubusercontent.com/42904441/140632472-69f811d7-adec-4010-8558-1088ff104e94.png)

# Вывод

Если сравнивать Prometheus и SQL, то скорость поиска и извлечения данных будет O(n), так как в обеих БД данные проиндексированы

В Prometheus памяти используется больше, чем в SQL: 115.313.856 bytes vs 104.230.368 bytes

Prometheus - более удобное решение данной задачи, нежели чем SQL, так как предоставляет функционал визуализирования и удобной обработки всех погодных метрик