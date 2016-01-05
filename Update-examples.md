##Simple update
        Person person = new Person();
        person.where(person.person_id.eq(param(TEST_INT_VALUE2)));

        Update<Person> update = new PostgresUpdate<Person>(person);
        update.set(person.person_id, TEST_INT_VALUE);
        update.set(person.first_name, TEST_STRING_VALUE);
        update.set(person.last_name, TEST_STRING_VALUE2);
        update.set(person.birth_date, TEST_DATE_VALUE1);
        update.set(person.person_type_id, TEST_SHORT_VALUE);

>update public.person as t0 set (person_id,first_name,last_name,birth_date,person_type_id) = (?,?,?,?,?) <br>
where t0.person_id = ?

##Update from select

        Person person = new Person();
        person.where(person.person_id.eq(param(TEST_INT_VALUE)));

        Person person1 = new Person();
        person1.where(person1.person_id.eq(person.person_id));

        Update<Person> update = new PostgresUpdate<Person>(person);
        update.set(person.person_type_id, SQLFunction.plus(person1.person_type_id,person.person_type_id));
        update.set(person.first_name, person1.first_name);

> update public.person as t0 set (person_type_id,first_name) = (t1.person_type_id + t0.person_type_id,t1.first_name) <br>
from public.person t1 <br>
where t1.person_id = t0.person_id and t0.person_id = ?