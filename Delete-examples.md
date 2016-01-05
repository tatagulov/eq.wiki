##Simple delete
        Person person = new Person();
        person.where(person.person_type_id.eq(param(TEST_SHORT_VALUE)));

        PostgresDelete delete = new PostgresDelete(person);

> delete from public.person t0 where t0.person_type_id = ?

##Delete with subselect

        PersonMove personMove = new PersonMove();
        personMove.where(personMove.to_dep_id.eq(param(TEST_SHORT_VALUE)));

        Select select = new PostgresSelect();
        select.select(personMove.person_id);

        Person person = new Person();
        person.where(person.person_id.in(select.asExpression()));

        PostgresDelete delete = new PostgresDelete(person);

> delete from public.person t0 <br>
where t0.person_id in (select t1.person_id from public.person_move t1 where t1.to_dep_id = ?)