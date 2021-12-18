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
![sql_schema](https://user-images.githubusercontent.com/42904441/146656433-1fd97089-52ba-4f5e-b450-9822a6f911f4.png)

## Список сущностей
1. Regions – cущность региона включает в себя следующие атрибуты:
   * region_id: Tinyint – уникальный идентификатор региона(1 - 16)
   * region: Char(30) – название региона
1. Time units - сущность типа времени:
   * time_unit_id: Smallint unsigned - уникальный id типа времени(1-4)
   * time_unit: Char(10) - название типа времени
1. MAS observations
   * start_time: Date – начало отсчета измерений.
   * end_time: Date – конец отсчета измерений.
   * groundfrost: Float – подсчет дней, когда минимальная температура травы ниже 0.
   * snowLying: Float – подсчет дней, когда более 50% территории покрыто снегом в 09:00 UTC.
   * psl: Float – среднее часовое (или трехчасовое) среднее давление на уровне моря.
   * hurs: Float – средняя почасовая (или трехчасовая) относительная влажность.
   * pv: Float – cреднее почасовое (или трехчасовое) давление пара.
   * sun: Float – продолжительность яркого солнечного сияния.
   * sfcWind: Float – средняя часовая скорость ветра на высоте 10 м над уровнем земли.
   * time_unit: Smallunsigned - поле идентификатора типа времени.
   * id_region: Tinyint - поле идентификатора региона.
1. MA observations
   * start_time: Date – начало отсчета измерений.
   * end_time: Date – конец отсчета измерений.
   * tas: Float – среднесуточная средняя температура воздуха за год.
   * time_unit: Smallunsigned - поле идентификатора типа времени.
   * id_region: Tinyint - поле идентификатора региона.
1. MADS observations
   * start_time: Date – начало отсчета измерений.
   * end_time: Date – конец отсчета измерений.
   * tasmax: Float – средняя суточная максимальная температура воздуха.
   * tasmin: Float – средняя дневная минимальная температура воздуха.
   * rainfall: Float – общее количество осадков.
   * time_unit: Smallunsigned - поле идентификатора типа времени.
   * id_region: Tinyint - поле идентификатора региона.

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

) * 16 = 6.866.304 bytes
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
(((2020 - 1862) * 365 + 32) * timestamp + ((2020 - 1960) * 365 + 16) * (tasmax + tasmin) + 
((2020 - 1891) * 365 + 32) * rainfall)
) * 16 = 11.175.596 bytes
```
Избыточность модели данных: 11.175.596 / 6.866.304 = 1.6276

Prometheus, являясь БД временных рядов, позволяет оптимизировать использование одного и того же значения на временном промежутке, используя ссылочные типы данных

БД хранит в себе timestamp (в мс), размер которого 4 байта, каждое значение в БД - float (вне зависимости от того, действительно ли мы используем числа с плавающей точкой) ([PromCon 2016](https://www.youtube.com/watch?v=HbnGSNEjhUc))

## SQL
Фактический объем:
```
(
(2020 - 1929) * (start_time + end_time + time_unit + id_region + groundfrost + hurs + psl + pv + sfcWind + snowlying + sun) * (12 + 4 + 1) * 16 +

(2020 - 1884) * (start_time + end_time + time_unit + id_region + tas) * (12 + 4 + 1) * 16 +

(2020 - 1862) * (start_time + end_time + time_unit + id_region + tas_max + tas_min + rainfall) * (12 + 4 + 365 + 1) * 16
) = 22.016.064 bytes
```
Избыточность модели данных: 22.016.064 / 6.866.304 = 3.20639226

# Направление роста модели
## NoSQL
* По годам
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
* MAS = Y * (start_time + end_time + time_unit + id_region + groundfrost + hurs + psl + pv + sfcWind + snowlying + sun) * N

* MA = Y * (start_time + end_time + time_unit + id_region + tas) * N

* MADS = Y * (start_time + end_time + time_unit + id_region + tas_max + tas_min + rainfall) * N

Где 
* N – количество регионов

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
select *
    from MADS as observ
    where start_time >= 2001-10-03
              && end_time <= 2001-10-05
              && id_region = (select DISTINCT Regions.id
                                from Regions
                                where Regions.region = 'Wales');
```
Пример фильтрации данных погодных наблюдений с заморазками > 10 в период с 2010-05-10 до 2010-10-10 для Восточной Англии.
```
select *
    from Regions, MAS as observ
    where && id_region = (select DISTINCT Regions.id
                                from Regions
                                where Regions.region = 'East England')
              && start_time >= 2002010-05-1000
              && end_time <= 2010-10-10
              && groundfrost > 10;
```
Так как в sql индексируются уникальные поля, то запрос на извлечения данных за временной промежуток зависит только от извлечения данных с жесткого диска. Если необходимо отфильтровать данные по определенным значениям, то запрос будет работать O(n), где n длинна временного промежутка, так как каждую запись нужно будет проверить на соответствие предикату.

# Пример хранения данных
![exmpl](https://user-images.githubusercontent.com/42904441/140632472-69f811d7-adec-4010-8558-1088ff104e94.png)

# Вывод

Если сравнивать Prometheus и SQL, то скорость поиска и извлечения данных будет O(n), так как в обеих БД данные проиндексированы

Скорость роста модели SQL сильно выше, чем в Prometheus, так как метрики разделены по годам, в отличие от нереляционной, в которой каждая метрика имеет свой ключ

Prometheus - более удобное, быстрое и экономичное решение данной задачи, нежели чем SQL, так как предоставляет функционал визуализирования и удобной обработки всех погодных метрик, помимо преимуществ модели хранения.