###Simple select
        Person person = new Person();

        Select select = createSelect();
        select.select(person.person_id);
        select.select(person.person_type_id);
> select t0.person_id,t0.person_type_id from public.person t0


##Select with join
        Person person = new Person();
        PersonType personType = person.person_type_id.innerPersonType();

        Select select = createSelect();
        select.select(person.person_id);
        select.select(personType.person_type_name);
> select t0.person_id,t1.person_type_name <br>
  from public.person t0 <br>
  inner join public.person_type t1 on t0.person_type_id = t1.person_type_id

##Select with where 
        Person person = new Person();
        person.where(person.person_id.eq(param(TEST_INT_VALUE)));

        Select select = createSelect();
        select.select(person.last_name);
> select t0.last_name from public.person t0 where t0.person_id = ?

##Select with order by
        Person person = new Person();

        Select select = createSelect();
        select.select(person.person_id);
        select.select(person.first_name);

        select.orderBy(person.person_id);
        select.orderBy(person.first_name);
> select t0.person_id,t0.first_name from public.person t0 order by t0.person_id asc,t0.first_name asc

##Select with groupBy
        Person person = new Person();

        Select select = createSelect();
        select.select(person.person_type_id);
        select.select(count(person.person_id).as("cnt"));
> select t0.person_type_id,count(t0.person_id) as cnt from public.person t0 group by t0.person_type_id



##Select with Having
        Person person = new Person();

        Select select = createSelect();
        select.select(person.person_type_id);

        select.having(TwoCondition.eq(count(person.person_id), param(TEST_LONG_VALUE)));
        select.having(TwoCondition.eq(max(person.person_id), value(TEST_INT_VALUE)));
        select.having(TwoCondition.eq(max(person.person_id), count(person.person_id)));
> select t0.person_type_id  <br>
from public.person t0 <br>
group by t0.person_type_id <br>
having count(t0.person_id) = ? <br>
and max(t0.person_id) = 1 <br>
and max(t0.person_id) = count(t0.person_id)

##Select with Subselect

        final PersonMove personMove = new PersonMove();

        PostgresSelect subSelect = createSelect();

        AliasColumn<? extends Select, Integer> personId = subSelect.select(personMove.person_id);
        AliasColumn<? extends Select, Long> personCnt = subSelect.select(count(personMove.person_id).as("cnt"));

        Person person = new Person();
        person.join(JoinType.inner, person.person_id, personId);

        Select select = createSelect();
        select.select(person.first_name);
        select.select(person.last_name);
        select.select(personCnt);
###or use class 
        final PersonMove personMove = new PersonMove();

        class MyView extends PostgresSelect {
            AliasColumn<MyView,Integer> personId = new AliasColumn<MyView,Integer>(this,personMove.person_id);
            AliasColumn<MyView,Long> personCnt = new AliasColumn<MyView,Long>(this, count(personMove.person_id).as("cnt"));
        }

        Person person = new Person();
        MyView myView = person.join(JoinType.inner, person.person_id, new MyView().personId);

        Select select = createSelect();
        select.select(person.first_name);
        select.select(person.last_name);
        select.select(myView.personCnt);

> select t0.first_name,t0.last_name,t1.cnt <br>
from public.person t0  <br>
inner join (select t2.person_id,count(t2.person_id) as cnt from public.person_move t2 group by t2.person_id) t1 <br>
on t0.person_id = t1.person_id

##Inline select
        Person person = new Person();

        PersonMove personMove = new PersonMove();
        personMove.where(personMove.person_id.eq(person.person_id));

        Select subBaseSelect = createSelect();
        subBaseSelect.select(max(personMove.move_date));

        Select select = createSelect();
        select.select(person.person_id);
        select.select(subBaseSelect.asAliasExpression("max_move_date"));

>select <br>
t0.person_id,<br>
(select max(t1.move_date) from public.person_move t1 where t1.person_id = t0.person_id) as max_move_date <br>
from public.person t0

##Select with union

        Person person1 = new Person();
        person1.where(person1.person_type_id.eq(param(TEST_SHORT_VALUE)));

        Select select = createSelect();
        select.select(person1.first_name);
        select.select(person1.last_name);

        Person person2 = new Person();
        person2.where(person2.person_type_id.eq(param(TEST_SHORT_VALUE2)));

        PostgresSelect select2 = createSelect();
        select2.select(person2.first_name);
        select2.select(person2.last_name);

        select.unionAll(select2);

> select t0.first_name,t0.last_name from public.person t0 where t0.person_type_id = ? <br>
union all <br>
select t1.first_name,t1.last_name from public.person t1 where t1.person_type_id = ?

for more example see tests...