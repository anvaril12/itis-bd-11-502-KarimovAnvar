1) Триггеры

1.1) NEW

1.1.1) Перед сохранением email убирает пробелы по краям и переводит его в нижний регистр

create or replace function normalize_owner_email()
returns trigger
language plpgsql
as $$
begin
new.email := lower(trim(new.email));
return new;
end;
$$;

create trigger normalize_owner_email_trigger
before insert or update on owner for each row execute function normalize_owner_email();

update owner set email = ' ivan@mail.ru ' where owner_id = 1;

select email from owner where owner_id = 1;

![1.1.1.png](screenshots/1.1.1.png)

1.1.2) Запретить менять владельца уже зарегистрированного автомобиля.

create or replace function prevent_car_owner_change()
returns trigger
language plpgsql
as $$
begin
if new.owner_id is distinct from old.owner_id then
raise exception
'Нельзя изменить владельца автомобиля с % yf %',
old.owner_id,
new.owner_id;
end if;
return new;
end;
$$;

create trigger car_owner_change_trigger
before update on car for each row execute function prevent_car_owner_change();

update car set owner_id = 2 where owner_id = 1;

![1.1.2.png](screenshots/1.1.2.png)

1.2) OLD

1.2.1) При удалении автомобиля вывести его прежние данные

create or replace function notify_car_delete()
returns trigger
language plpgsql
as $$
begin
raise notice 'Удаляется автомобиль: id = %, номер = %, владелец = %',
old.car_id,
old.plate_number,
old.owner_id;
return old;
end;
$$;

create trigger notify_car_delete_trigger
before delete on car for each row execute function notify_car_delete();

begin;
delete from car where car_id = 1;
rollback;

![1.2.1.png](screenshots/1.2.1.png)

1.2.2) Если dock_number меньше или равен нулю, выдать ошибку: «Номер причала должен быть положительным

create or replace function dock_number_func()
returns trigger
language plpgsql
as $$
begin
if new.dock_number <= 0 then
raise exception 'Номер причала должен быть больше 0, получено: %',
new.dock_number;
end if;
return new;
end;
$$;

create trigger dock_number_more_zero_trigger
before insert on boat for each row execute function dock_number_func();

insert into boat(boat_id, owner_id, boat_model_id, dock_number) values (1, 1, 1, 0);

![1.2.2.png](screenshots/1.2.2.png)

1.3) BEFORE

1.3.1) Запретить добавлять модель самолёта, если capacity <= 0

create or replace function airplane_capacity_more_zero()
returns trigger
language plpgsql
as $$
begin
if new.capacity <= 0 then
raise exception 'Вместимость самолета должна быть больше 0, получено: %',
new.capacity;
end if;
return new;
end;
$$;

create trigger airplane_capacity_more_zero_trigger
before insert on airplane_model for each row execute function airplane_capacity_more_zero();

insert into airplane_model(airplane_model_id, brand_id, name, capacity)
values (1,1,'Фил', 0);

![1.3.1.png](screenshots/1.3.1.png)

1.3.2) Запретить менять car_model_id у существующего автомобиля

create or replace function update_car_model_id()
returns trigger
language plpgsql
as $$
begin
if new.car_model_id != old.car_model_id then
raise exception 'Нельзя поменять car_model_id у car_id';
end if;
return new;
end;
$$;

create or replace trigger update_car_model_id_trigger
before update on car for each row execute function update_car_model_id();

update car set car_model_id = 2 where car_id = 1;

![1.3.2.png](screenshots/1.3.2.png)

1.4) AFTER

1.4.1) после добавления автомобиля выведи через RAISE NOTICE 
сообщение «Добавлен автомобиль: id=%, номер=%»

create or replace function get_message_after_car_insert()
returns trigger
language plpgsql
as $$
begin
raise notice 'Добавлен автомобиль: car_id %, номер %',
new.car_id,
new.plate_number;
return new;
end;
$$;

create or replace trigger get_message_after_car_insert_trigger
after insert on car for each row execute function get_message_after_car_insert();

insert into car (owner_id, car_model_id, plate_number) values (1,1,'ААААААА')

![1.4.1.png](screenshots/1.4.1.png)


1.4.2) Если номер причала изменился, выведи «Лодка id=% перемещена с причала % на причал %»

create or replace function get_message_after_update_dock_number()
returns trigger
language plpgsql
as $$
begin
if new.dock_number != old.dock_number then
raise notice 'Номер причала изменился с % на %',
old.dock_number,
new.dock_number;
return new;
end if;
end;
$$;

create or replace trigger get_message_after_update_dock_number_trigger
after update on boat for each row execute function get_message_after_update_dock_number();

update boat set dock_number = 2 where boat_id = 1;

![1.4.2.png](screenshots/1.4.2.png)

1.5) 

1.5.1) После изменения телефона выводим сообщение для каждого владельца

create or replace function notify_owner_phone_update()
returns trigger
language plpgsql
as $$
begin
if new.phone is distinct from old.phone then
raise notice 'Владелец: id = %, телефон изменен с % на %',
new.owner_id,
old.phone,
new.phone;
end if;
return null;
end;
$$;

create or replace trigger notify_owner_phone_update_trigger
after update on owner for each row execute function notify_owner_phone_update();

update owner set phone = '32905894258' where owner_id = 2;

![1.5.1.png](screenshots/1.5.1.png)

1.5.2) При смене владельца велосипеда выводить сообщение

create or replace function notify_owner_bike_update()
returns trigger
language plpgsql
as $$
begin
if new.owner_id is distinct from old.owner_id then
raise notice 'Велосипед id=%: владелец изменён с % на %',
new.owner_id,
old.owner_id,
new.owner_id;
end if;
return new;
end;
$$;

create or replace trigger notify_owner_bike_update_trigger
after update on bike for each row execute function notify_owner_bike_update();

update bike set owner_id = 3 where owner_id = 2;

![1.5.2.png](screenshots/1.5.2.png)

1.6) statement level

1.6.1 Одно сообщение когда update bike

create or replace function notify_bike_update_statement()
returns trigger
language plpgsql
as $$
begin
raise notice 'Запрос update к таблице bike выполнен';
return null;
end;
$$;

create or replace trigger notify_bike_update_statement_trigger
after update on bike for each statement execute function notify_bike_update_statement();

update bike set bike_model_id = 2 where bike_id = 1;

![1.6.1.png](screenshots/1.6.1.png)

1.6.2) Создай сообщение который выводит запрос удаления автомобилей выполнен

create or replace function notify_car_delete()
returns trigger
language plpgsql
as $$
begin
raise notice 'Запрос удаления автомобилей выполнен';
return null;
end;
$$;

create or replace trigger notify_car_delete_trigger
after delete on car for each statement execute function notify_car_delete();

delete from car where car_id = 1;

![1.6.1.png](screenshots/1.6.1.png)

2) Запрос на отображение списка всех триггеров

select
c.relname as table_name,
t.tgname as trigger_name,
pg_get_triggerdef(t.oid) as definition
from pg_trigger as t
join pg_class as c on c.oid = t.tgrelid
join pg_namespace as n on n.oid = c.relnamespace
where not t.tgisinternal
and n.nspname = 'public'
order by table_name, trigger_name;

![2.png](screenshots/2.png)

3) Кроны

3.1.1) Ежедневный подсчёт автомобилей

create table car_daily_stats (
report_date date primary key,
cars_count bigint not null
);

select cron.schedule(
'count_cars_daily',
'0 23 * * *',
$$
insert into car_daily_stats (report_date, cars_count)
select current_date, count(*)
from car
on conflict (report_date)
do update set cars_count = excluded.cars_count;
$$
);

3.1.2) каждый день в 22:00 сохранять количество велосипедов.

create table bike_daily_stats(
report_date date primary key,
bike_count bigint not null
);

select cron.schedule(
'count_bikes_daily',
'0 22 * * *',
$$
insert into bike_daily_stats (report_date, bike_count)
select current_date, count(*) from bike
on conflict (report_date)
do update set bike_count = excluded.bike_count
$$
);

3.1.3) каждое воскресенье в 21:00 сохранять количество владельцев.

create table owner_weekly_stats (
report_date date primary key,
owners_count bigint not null
);

select cron.schedule(
'count_owners_weekly',
'0 21 * * 0',
$$
insert into owner_weekly_stats (report_date, owners_count)
select current_date, count(*) from owner
on conflict (report_date)
do update set owners_count = excluded.owners_count;
$$
);

3.2) запрос на просмотр выполнения кронов

select jobid, runid, status, return_message, start_time, end_time
from cron.job_run_details
order by start_time desc

![3.2.png](screenshots/3.2.png)

3.3) запрос на просмотр кронов

select jobid, jobname, schedule, command, active
from cron.job
order by jobid;

![3.3.png](screenshots/3.3.png)


