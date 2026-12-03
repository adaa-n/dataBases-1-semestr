# HW: триггеры и кроны

# Подготовка: таблицы для логов

Триггеры и кроны будут записывать данные в отдельные таблицы, поэтому сначала создаём их

```sql
-- удалённые животные
create table deleted_animals (
    id serial primary key,
    animal_id int,
    name varchar(100),
    species varchar(50),
    deleted_at timestamp default now()
);

-- смены телефона волонтёров
create table volunteer_phone_log (
    log_id serial primary key,
    volunteer_id int,
    old_phone varchar(20),
    new_phone varchar(20),
    change_time timestamp default now()
);

-- общий лог действий
create table action_log (
    log_id serial primary key,
    table_name varchar(50),
    operation varchar(20),
    log_time timestamp default now()
);

-- статистика по животным (для крона)
create table shelter_stats (
    stat_id serial primary key,
    animals_total int,
    animals_available int,
    stat_time timestamp default now()
);
```

# Блок 1: триггеры

## 1. NEW и OLD

### Триггер 1.1
Приводить email посетителя к нижнему регистру перед добавлением. `new` содержит добавляемую строку, поэтому её можно изменить до записи в таблицу

```sql
create or replace function lower_visitor_email()
returns trigger as $$
begin
    new.email := lower(new.email);
    return new;
end;
$$ language plpgsql;

create trigger before_insert_visitors
before insert on visitors
for each row
execute function lower_visitor_email();
```

Проверка

```sql
insert into visitors (name, phone, email, registration_year)
values ('Тестов Тест Тестович', '+79990000000', 'TEST@Mail.RU', 2026);

select name, email
from visitors
where name = 'Тестов Тест Тестович';
```
![1.1.png](images/1.1.png)

### Триггер 1.2
Сохранять данные удалённого животного в таблицу `deleted_animals`. При `delete` нет `new`, зато есть `old` - строка, которая была удалена

```sql
create or replace function save_deleted_animal()
returns trigger as $$
begin
    insert into deleted_animals (animal_id, name, species)
    values (old.animal_id, old.name, old.species);
    return old;
end;
$$ language plpgsql;

create trigger after_delete_animals
after delete on animals
for each row
execute function save_deleted_animal();
```

Проверка

```sql
insert into animals (name, species, age, status, shelter_id)
values ('Тестик', 'кот', 1, 'available', 1);

delete from animals
where name = 'Тестик';

select animal_id, name, species, deleted_at
from deleted_animals;
```
![1.2.png](images/1.2.png)

## 2. BEFORE и AFTER

### Триггер 2.1
Не давать добавить смену, в которой время окончания не больше времени начала. `before` срабатывает до записи, поэтому ошибка отменяет вставку

```sql
create or replace function check_shift_time()
returns trigger as $$
begin
    if new.end_time <= new.start_time then
        raise exception 'Время окончания смены должно быть больше времени начала';
    end if;
    return new;
end;
$$ language plpgsql;

create trigger before_insert_update_shifts
before insert or update on shifts
for each row
execute function check_shift_time();
```

Проверка (смена заканчивается раньше, чем начинается, поэтому будет ошибка)

```sql
insert into shifts (volunteer_id, date, start_time, end_time, role)
values (1, '2024-03-20', '15:00', '12:00', 'выгул');

select *
from shifts
where date = '2024-03-20';
```
![2.1.png](images/2.1.png)

### Триггер 2.2
Когда заявка на усыновление одобрена, ставить животному статус `adopted`. `after` срабатывает после того, как заявка уже изменена

```sql
create or replace function set_animal_adopted()
returns trigger as $$
begin
    if new.status = 'approved' then
        update animals
        set status = 'adopted'
        where animal_id = new.animal_id;
    end if;
    return new;
end;
$$ language plpgsql;

create trigger after_update_applications
after update on adoption_applications
for each row
execute function set_animal_adopted();
```

Проверка

```sql
update adoption_applications
set status = 'approved'
where application_id = 4;

select a.name, a.status
from animals a
join adoption_applications ap on ap.animal_id = a.animal_id
where ap.application_id = 4;
```
![2.2.png](images/2.2.png)

## 3. Row level и Statement level

### Триггер 3.1
Записывать в лог каждую смену телефона волонтёра. Триггер уровня строки (`for each row`) срабатывает для каждой изменённой строки, условие `when` пропускает изменения, где телефон не поменялся

```sql
create or replace function log_phone_change()
returns trigger as $$
begin
    insert into volunteer_phone_log (volunteer_id, old_phone, new_phone)
    values (old.volunteer_id, old.phone, new.phone);
    return new;
end;
$$ language plpgsql;

create trigger after_update_volunteers
after update on volunteers
for each row
when (old.phone <> new.phone)
execute function log_phone_change();
```

Проверка (меняем телефон у двух волонтёров одним запросом - в логе будет две записи)

```sql
update volunteers
set phone = '+79001112233'
where volunteer_id in (1, 2);

select volunteer_id, old_phone, new_phone
from volunteer_phone_log;
```
![3.1.png](images/3.1.png)

### Триггер 3.2
Записывать в общий лог факт удаления смен. Триггер уровня оператора (`for each statement`) срабатывает один раз на весь запрос, и в нём нет `new` и `old`

```sql
create or replace function log_statement()
returns trigger as $$
begin
    insert into action_log (table_name, operation)
    values (tg_table_name, tg_op);
    return null;
end;
$$ language plpgsql;

create trigger after_delete_shifts
after delete on shifts
for each statement
execute function log_statement();
```

Проверка (удаляем три смены одним запросом - в логе будет одна запись)

```sql
insert into shifts (volunteer_id, date, start_time, end_time, role) values
(1, '2024-04-01', '09:00', '10:00', 'тест'),
(2, '2024-04-01', '09:00', '10:00', 'тест'),
(3, '2024-04-01', '09:00', '10:00', 'тест');

delete from shifts
where role = 'тест';

select *
from action_log;
```
![3.2.png](images/3.2.png)

# Блок 2: список триггеров

## 4. Отображение списка триггеров

### Запрос 4.1
Вывести все триггеры: на какой таблице висят, на какое событие, когда срабатывают (before / after) и на каком уровне (row / statement)

```sql
select
    trigger_name,
    event_object_table as table_name,
    event_manipulation as event,
    action_timing,
    action_orientation
from information_schema.triggers
order by event_object_table;
```
![4.1.png](images/4.1.png)

### Запрос 4.2
Вывести триггеры через системную таблицу `pg_trigger`. Условие `not tgisinternal` убирает служебные триггеры, которые PostgreSQL создаёт сам для внешних ключей

```sql
select
    tgname as trigger_name,
    tgrelid::regclass as table_name
from pg_trigger
where not tgisinternal;
```
![4.2.png](images/4.2.png)

# Блок 3: кроны

## 5. Создание кронов

Для кронов нужно расширение `pg_cron`

```sql
create extension if not exists pg_cron;
```

Расписание в формате `минута час день месяц день_недели`. Чтобы выполнение можно было увидеть сразу, кроны поставлены на запуск каждые 1-3 минуты

### Крон 5.1
Каждую минуту сохранять статистику: сколько всего животных и сколько из них доступны для усыновления

```sql
select cron.schedule(
    'shelter_stats_every_minute',
    '* * * * *',
    $$
    insert into shelter_stats (animals_total, animals_available)
    values (
        (select count(*) from animals),
        (select count(*) from animals where status = 'available')
    )
    $$
);
```
![5.1.png](images/5.1.png)

### Крон 5.2
Каждые 2 минуты удалять из `deleted_animals` записи старше 30 дней

```sql
select cron.schedule(
    'clean_deleted_animals',
    '*/2 * * * *',
    $$
    delete from deleted_animals
    where deleted_at < now() - interval '30 days'
    $$
);
```
![5.2.png](images/5.2.png)

### Крон 5.3
Каждые 3 минуты отклонять заявки, которые висят в статусе `pending` дольше 180 дней

```sql
select cron.schedule(
    'reject_old_applications',
    '*/3 * * * *',
    $$
    update adoption_applications
    set status = 'rejected', comment = 'заявка просрочена'
    where status = 'pending'
      and application_date < current_date - 180
    $$
);
```
![5.3.png](images/5.3.png)

## 6. Просмотр кронов

### Запрос 6.1
Вывести все созданные кроны: имя, расписание, команду и включён ли он

```sql
select
    jobid,
    jobname,
    schedule,
    command,
    active
from cron.job;
```
![6.1.png](images/6.1.png)

### Запрос 6.2
Вывести историю выполнения кронов: статус, результат и время запуска. Последние запуски идут первыми

```sql
select
    jobid,
    status,
    return_message,
    start_time,
    end_time
from cron.job_run_details
order by start_time desc;
```
![6.2.png](images/6.2.png)

### Запрос 6.3
Проверить, что первый крон действительно работает: в `shelter_stats` каждую минуту появляется новая строка

```sql
select *
from shelter_stats
order by stat_time desc;
```
![6.3.png](images/6.3.png)

## 7. Удаление кронов

После проверки кроны лучше отключить, иначе они будут работать каждую минуту

```sql
select cron.unschedule('shelter_stats_every_minute');
select cron.unschedule('clean_deleted_animals');
select cron.unschedule('reject_old_applications');
```
