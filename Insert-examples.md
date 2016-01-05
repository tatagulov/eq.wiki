
##Simple insert

        Person person = new Person();
        Insert<Person> insert = new PostgresInsert<Person>(person);
        insert.set(person.person_id,TEST_INT_VALUE);
        insert.set(person.first_name,TEST_STRING_VALUE);
        insert.set(person.last_name,TEST_STRING_VALUE2);
        insert.set(person.birth_date,TEST_DATE_VALUE1);
        insert.set(person.person_type_id, value(TEST_SHORT_VALUE));
> insert into public.person(person_id,first_name,last_name,birth_date,person_type_id) values(?,?,?,?,1)

##Insert from select

        Person person = new Person();

        PersonMove personMove = new PersonMove();
        Insert<PersonMove> insert = new PostgresInsert<PersonMove>(personMove);
        insert.set(personMove.person_id,person.person_id);
        insert.set(personMove.from_dep_id,TEST_SHORT_VALUE);
        insert.set(personMove.to_dep_id,TEST_SHORT_VALUE2);
        insert.set(personMove.person_move_id,TEST_INT_VALUE);
        insert.set(personMove.move_date,TEST_DATE_VALUE1);

        insert.limit(10l);
> insert into public.person_move(person_id,from_dep_id,to_dep_id,person_move_id,move_date) <BR>
select t0.person_id,?,?,?,? from public.person t0 limit 10