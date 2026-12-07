1) Налить данные в таблицы

insert into owner (last_name, first_name, phone, email)
select
'Фамилия' || g,
'Имя' || g,
'+7' || lpad(g::text, 10, '0'),
'owner' || g || '@example.com'
from generate_series(1, 400000) as g;

![1.png](screenshots/1.png)

2) Всего 4 запросов ( >,  =, %like, like%). Можно SELECT/UPDATE/DELETE

2.1) >
explain (analyse, buffers)
select * from owner where phone > '+7832423423'
![2.1.png](screenshots/2.1.png)

2.2) =
explain (analyse , buffers )
select * from owner where phone = '+79870650466'
![2.2.png](screenshots/2.2.png)

2.3) %like
explain (analyse , buffers )
select * from owner where phone like '%0001'
![2.3.png](screenshots/2.3.png)

2.4) like%
explain (analyse , buffers )
select * from owner where phone like '+7000000%'
![2.4.png](screenshots/2.4.png)

4) Описание результатов без индексов 

Во всех четырёх запросах без индекса использовался 
Parallel Seq Scan — параллельный просмотр всей таблицы owner с проверкой условия для каждой строки.

1. phone > '+7832423423' — найдены 2 строки. 
Время выполнения — 23.966 мс.

2. phone = '+79870650466' — совпадений нет. 
Время выполнения — 24.304 мс.

3. phone LIKE '%0001' — найдены 40 телефонов, заканчивающихся на 0001. 
Время выполнения — 31.515 мс. 

4. phone LIKE '+7000000%' — найдены 9999 телефонов с указанным началом. 
Время выполнения — 25.459 мс. 

5) Сравнение 4 запросов с индексом и без индекса 
(различие времени и сканирования EXPLAIN, ANALYZE, BUFFERS) для B-tree и Hash 

5.1 ) B-tree

create index idx_owner_phone_btree on owner using btree (phone);

5.1.1) >
explain (analyse, buffers)
select * from owner where phone > '+7832423423'
![5.1.1.png](screenshots/5.1.1.png)

5.1.2) =
explain (analyse , buffers )
select * from owner where phone = '+79870650466'
![5.1.2.png](screenshots/5.1.2.png)

5.1.3) %like
explain (analyse , buffers )
select * from owner where phone like '%0001'
![5.1.3.png](screenshots/5.1.3.png)

5.1.4) like%
explain (analyse , buffers )
select * from owner where phone like '+7000000%'
![5.1.4.png](screenshots/5.1.4.png)

5.2) Hash

create index idx_owner_phone_hash
on owner using hash (phone)

5.2.1) >
explain (analyze, buffers)
select * from owner
where phone > '+7832423423';
![5.2.1.png](screenshots/5.2.1.png)

5.2.2) =
explain (analyze, buffers)
select * from owner
where phone = '+79870650466';
![5.2.2.png](screenshots/5.2.2.png)

5.2.3) %like
explain (analyze, buffers)
select * from owner
where phone like '%0001';
![5.2.3.png](screenshots/5.2.3.png)

5.2.4) like%
explain (analyze, buffers)
select * from owner
where phone like '+7000000%';
![5.2.4.png](screenshots/5.2.4.png)

6) Выводы
![6.png](screenshots/6.png)

Для > лучше сработал B-tree: вместо просмотра таблицы использовался Index Scan, 
а количество обращений к страницам уменьшилось до shared hit=4. 
Hash сравнение > не поддерживает, поэтому с ним остался полный просмотр.

Для = подошли оба индекса. B-tree выполнил запрос с shared hit=3, 
Hash — с shared hit=2. В этом замере Hash оказался быстрее, 
но по одному запуску нельзя утверждать, что он всегда быстрее B-tree.

Для LIKE '%0001' не помог ни один индекс. 
Во всех трёх вариантах остался Parallel Seq Scan и shared hit=5235. 
Поиск по окончанию строки потребовал проверки всех записей. 
Разница во времени между запусками сама по себе не говорит об ухудшении из-за индексов.

Для LIKE '+7000000%' лучше сработал B-tree.
База использовала Index Scan и ограничила поиск диапазоном значений с нужным началом.
Получено shared hit=127 read=38, время сократилось до 5.829 мс. Hash здесь не использовался.

В этих запросах B-tree оказался наиболее полезным: ускорил сравнение >, 
точное совпадение и поиск по началу номера. Hash ускорил только точное совпадение. 
Для поиска по концу номера оба индекса оказались бесполезны.