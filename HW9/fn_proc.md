# HW9: хранимые процедуры и функции

# Блок 1: хранимые процедуры

## 1. Хранимые процедуры

### Запрос 1.1
Создать процедуру, которая добавляет нового посетителя и сама проставляет текущий год в `registration_year`. Процедуры вызываются через `call`.

```sql
create or replace procedure add_visitor(
    p_name varchar,
    p_phone varchar,
    p_email varchar
)
language plpgsql
as $$
begin
    insert into visitors (name, phone, email, registration_year)
    values (p_name, p_phone, p_email, extract(year from current_date)::int);
end;
$$;

call add_visitor('Кузнецова Анна Михайловна', '+79990005566', 'kuznetsova@mail.ru');

select visitor_id, name, email, registration_year
from visitors
order by visitor_id desc
limit 1;
```
![1.1.png](images/1.1.png)

### Запрос 1.2
Создать процедуру, которая одобряет заявку на усыновление и в той же процедуре меняет статус животного на «усыновлено» (изменение данных сразу в двух таблицах).

```sql
create or replace procedure approve_application(p_application_id int)
language plpgsql
as $$
begin
    update adoption_applications
    set status = 'approved'
    where application_id = p_application_id;

    update animals
    set status = 'adopted'
    where animal_id = (
        select animal_id
        from adoption_applications
        where application_id = p_application_id
    );
end;
$$;

call approve_application(12);

select
    ap.application_id,
    ap.status as application_status,
    a.name as animal_name,
    a.status as animal_status
from adoption_applications ap
join animals a on ap.animal_id = a.animal_id
where ap.application_id = 12;
```
![1.2.png](images/1.2.png)

### Запрос 1.3
Создать процедуру, которая записывает волонтёра на смену.

```sql
create or replace procedure register_shift(
    p_volunteer_id int,
    p_date date,
    p_start_time time,
    p_end_time time,
    p_role varchar
)
language plpgsql
as $$
begin
    insert into shifts (volunteer_id, date, start_time, end_time, role)
    values (p_volunteer_id, p_date, p_start_time, p_end_time, p_role);
end;
$$;

call register_shift(1, '2026-12-01', '10:00', '14:00', 'выгул');

select shifts_id, volunteer_id, date, start_time, end_time, role
from shifts
order by shifts_id desc
limit 1;
```
![1.3.png](images/1.3.png)

## 2. Просмотр процедур

### Запрос 2.1
Вывести список всех созданных процедур с их параметрами. Процедуры хранятся в системном каталоге `pg_proc`, у них `prokind = 'p'`.

```sql
select
    proname as procedure_name,
    pg_get_function_arguments(oid) as arguments
from pg_proc
where prokind = 'p'
  and pronamespace = 'public'::regnamespace
order by proname;
```
![2.1.png](images/2.1.png)

# Блок 2: хранимые функции

## 3. Хранимые функции

### Запрос 3.1
Создать функцию, которая переводит возраст животного из лет в месяцы, и использовать её в `select`.

```sql
create or replace function animal_age_in_months(p_age int)
returns int
language plpgsql
as $$
begin
    return p_age * 12;
end;
$$;

select
    name,
    age,
    animal_age_in_months(age) as age_in_months
from animals;
```
![3.1.png](images/3.1.png)

### Запрос 3.2
Создать функцию, которая проверяет, доступно ли животное для усыновления, и использовать её в `where`.

```sql
create or replace function is_available(p_status varchar)
returns boolean
language plpgsql
as $$
begin
    return p_status = 'available';
end;
$$;

select
    name,
    species,
    status
from animals
where is_available(status);
```
![3.2.png](images/3.2.png)

### Запрос 3.3
Создать функцию, которая считает длительность смены в часах по времени начала и окончания.

```sql
create or replace function shift_hours(p_start time, p_end time)
returns numeric
language plpgsql
as $$
begin
    return round(extract(epoch from (p_end - p_start))::numeric / 3600, 2);
end;
$$;

select
    shifts_id,
    role,
    start_time,
    end_time,
    shift_hours(start_time, end_time) as hours
from shifts
order by shifts_id;
```
![3.3.png](images/3.3.png)

## 4. Функции с переменными

Все переменные объявляются в блоке `declare` до `begin`. Результат запроса сохраняется в переменную через `into`, значение присваивается оператором `:=`.

### Запрос 4.1
Создать функцию, которая возвращает количество животных в приюте. Результат запроса сохраняется в переменную `animals_count`.

```sql
create or replace function shelter_animals_count(p_shelter_id int)
returns int
language plpgsql
as $$
declare
    animals_count int;
begin
    select count(*)
    into animals_count
    from animals
    where shelter_id = p_shelter_id;

    return animals_count;
end;
$$;

select
    s.name as shelter_name,
    shelter_animals_count(s.shelter_id) as animals_count
from shelters s;
```
![4.1.png](images/4.1.png)

### Запрос 4.2
Создать функцию, которая возвращает средний возраст животных заданного вида.

```sql
create or replace function avg_age_by_species(p_species varchar)
returns numeric
language plpgsql
as $$
declare
    result numeric;
begin
    select round(avg(age), 2)
    into result
    from animals
    where species = p_species;

    return result;
end;
$$;

select distinct
    species,
    avg_age_by_species(species) as avg_age
from animals;
```
![4.2.png](images/4.2.png)

### Запрос 4.3
Создать функцию, которая считает общее количество часов, отработанных волонтёром. Итог сначала накапливается в переменной, затем округляется через `:=`.

```sql
create or replace function volunteer_total_hours(p_volunteer_id int)
returns numeric
language plpgsql
as $$
declare
    total numeric;
begin
    select coalesce(sum(extract(epoch from (end_time - start_time))), 0)::numeric / 3600
    into total
    from shifts
    where volunteer_id = p_volunteer_id;

    total := round(total, 2);

    return total;
end;
$$;

select
    name as volunteer_name,
    volunteer_total_hours(volunteer_id) as total_hours
from volunteers
order by volunteer_id;
```
![4.3.png](images/4.3.png)

## 5. Просмотр функций

### Запрос 5.1
Вывести список всех созданных функций с параметрами и типом возвращаемого значения. Функции в `pg_proc` имеют `prokind = 'f'`.

```sql
select
    proname as function_name,
    pg_get_function_arguments(oid) as arguments,
    pg_get_function_result(oid) as returns
from pg_proc
where prokind = 'f'
  and pronamespace = 'public'::regnamespace
order by proname;
```
![5.1.png](images/5.1.png)

# Блок 3: блок DO и управляющие конструкции

## 6. Блок DO

### Запрос 6.1
Выполнить одноразовую чистку данных анонимным блоком: вернуть в статус «доступно» животных, которые числятся забронированными, но у которых нет ни одной заявки в обработке. Блок `do` не сохраняется в базе.

```sql
select animal_id, name, status
from animals
where status = 'reserved';
```
![6.1.1.png](images/6.1.1.png)

```sql
do $$
begin
    update animals a
    set status = 'available'
    where a.status = 'reserved'
      and not exists (
          select 1
          from adoption_applications ap
          where ap.animal_id = a.animal_id
            and ap.status = 'pending'
      );
end;
$$ language plpgsql;

select animal_id, name, status
from animals
order by animal_id;
```
![6.1.2.png](images/6.1.2.png)

## 7. Оператор IF

### Запрос 7.1
Создать функцию, которая определяет возрастную категорию животного с помощью `if ... elsif ... else`.

```sql
create or replace function animal_age_category(p_age int)
returns text
language plpgsql
as $$
declare
    category text;
begin
    if p_age is null then
        category := 'неизвестно';
    elsif p_age < 2 then
        category := 'молодое';
    elsif p_age < 5 then
        category := 'взрослое';
    else
        category := 'пожилое';
    end if;

    return category;
end;
$$;

select
    name,
    age,
    animal_age_category(age) as category
from animals
order by age;
```
![7.1.png](images/7.1.png)

## 8. Оператор CASE

### Запрос 8.1
Создать функцию, которая переводит статус заявки на русский язык с помощью оператора `case`.

```sql
create or replace function application_status_ru(p_status varchar)
returns text
language plpgsql
as $$
declare
    result text;
begin
    case p_status
        when 'pending' then result := 'В обработке';
        when 'approved' then result := 'Одобрено';
        when 'rejected' then result := 'Отклонено';
        else result := 'Неизвестно';
    end case;

    return result;
end;
$$;

select
    application_id,
    status,
    application_status_ru(status) as status_ru
from adoption_applications
order by application_id;
```
![8.1.png](images/8.1.png)

## 9. Цикл WHILE

### Запрос 9.1
Создать процедуру, которая в цикле `while` добавляет заданное количество тестовых посетителей.

```sql
create or replace procedure add_test_visitors(p_count int)
language plpgsql
as $$
declare
    i int := 1;
begin
    while i <= p_count loop
        insert into visitors (name, phone, email, registration_year)
        values (
            'Тестовый посетитель ' || i,
            '+7900000' || lpad(i::text, 4, '0'),
            'test_visitor_' || i || '@example.com',
            extract(year from current_date)::int
        );
        i := i + 1;
    end loop;
end;
$$;

call add_test_visitors(3);

select visitor_id, name, email
from visitors
where email like 'test_visitor_%'
order by visitor_id;
```
![9.1.png](images/9.1.png)

Убираем тестовые данные, чтобы не мешали дальнейшим запросам:

```sql
delete from visitors
where email like 'test_visitor_%';
```

## 10. Блок EXCEPTION

### Запрос 10.1
Создать функцию, которая добавляет посетителя и перехватывает ошибку нарушения уникальности почты. Вместо ошибки пользователь получает понятное сообщение.

```sql
create or replace function safe_add_visitor(
    p_name varchar,
    p_phone varchar,
    p_email varchar
)
returns text
language plpgsql
as $$
begin
    insert into visitors (name, phone, email, registration_year)
    values (p_name, p_phone, p_email, extract(year from current_date)::int);

    return 'Посетитель добавлен';
exception
    when unique_violation then
        return 'Ошибка: посетитель с такой почтой уже существует';
    when others then
        return 'Неизвестная ошибка: ' || sqlerrm;
end;
$$;

-- первый вызов: посетитель добавляется
select safe_add_visitor('Тестов Тест Тестович', '+79990009900', 'exception_test@mail.ru') as result;
```
![10.1.1.png](images/10.1.1.png)

```sql
-- повторный вызов с той же почтой: ошибка перехвачена
select safe_add_visitor('Тестов Тест Тестович', '+79990009900', 'exception_test@mail.ru') as result;
```
![10.1.2.png](images/10.1.2.png)

Убираем тестовые данные:

```sql
delete from visitors
where email = 'exception_test@mail.ru';
```

## 11. RAISE

### Запрос 11.1
Создать процедуру смены статуса животного, которая сообщает о ходе работы через `raise notice`, `raise info` и `raise warning`, а для несуществующего животного прерывает выполнение через `raise exception`.

```sql
create or replace procedure change_animal_status(
    p_animal_id int,
    p_new_status varchar
)
language plpgsql
as $$
declare
    current_status varchar;
begin
    select status
    into current_status
    from animals
    where animal_id = p_animal_id;

    if not found then
        raise exception 'Животное с id % не найдено', p_animal_id;
    end if;

    raise notice 'Старый статус: %, новый статус: %', current_status, p_new_status;

    if current_status = p_new_status then
        raise warning 'Статус уже равен %, изменений не будет', p_new_status;
        return;
    end if;

    update animals
    set status = p_new_status
    where animal_id = p_animal_id;

    raise info 'Статус животного % изменён', p_animal_id;
end;
$$;

-- обычный вызов: уведомления notice и info
call change_animal_status(1, 'reserved');
```
![11.1.1.png](images/11.1.1.png)

```sql
-- повторный вызов с тем же статусом: предупреждение warning
call change_animal_status(1, 'reserved');
```
![11.1.2.png](images/11.1.2.png)

```sql
-- несуществующее животное: ошибка exception прерывает выполнение
call change_animal_status(9999, 'reserved');
```
![11.1.3.png](images/11.1.3.png)
