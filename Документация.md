EasyQuery - это генератор SQL-запросов на основе метаданных базы данных.

###Зачем это нужно?
Проблемы нативного SQL в Java: 
* отсутствие валидации запроса во время компиляции;
* трудность в написании динамических запросов;
* сложность использования параметров в запросе.

EasyQuery решает эти проблемы, а также предоставляет следующие функции:
* автоматическая группировка;
* доступ к метаданным без подключения БД. 

###Как это работает?
Принцип работы библиотеки заключается в том, что на основании метаданных БД строится модель в виде Java классов. На основе этих классов формируется SQL-запрос. Любое ddl изменение отображается в модели, а модель валидируется компилятором.

###Поддержка СУБД

В данной версии библиотеки поддерживается Postgres, в будущем планируется поддержка других СУБД. 

***
#Примеры использования

##Использование select 
        Person person = new Person(); // Person - этот класс сгенерировал плагин на остове таблицы
        person.where(person.person_id.eq(ParamExpression.param(TEST_INT_VALUE))); // фильтр 

        Select select = new PostgresSelect(); // создаем экземпляр класса Select
        select.select(person.last_name);  // выбираем поле
        select.select(person.first_name); // выбираем поле

        String sql = select.getSQL(); // получаем SQL-строку
        Object[] values = select.getValues(); // получаем параметры 

##Как запускать запросы
Здесь приводиться универсальный вариант для всех типов запросов

        Connection connection = ... 
        PreparedStatement ps = connection.prepareStatement(sql);
        for (int i = 0; i < values.length; i++) {
            Object value = values[i];
            ps.setObject(i+1,value);
        }
        ResultSet resultSet = ps.executeQuery();
        while (resultSet.next()) {
            ...
        }
        resultSet.close();
        ps.close();

или можно использовать Spring JDBCTempate

        jdbcTemplate.query(select.getSQL(), select.getValues(), new RowMapper<PojoClass>() {
            @Override
            public PojoClass mapRow(ResultSet resultSet, int i) throws SQLException {
                 ...
            }
        });

##Использование insert 

        Person person = new Person();  // Person - этот класс сгенерировал плагин на основе таблицы
        Insert<Person> insert = new PostgresInsert<Person>(person); // создание экземпляра класса Insert
        insert.set(person.person_id,TEST_INT_VALUE); // выставляем значение как параметр
        insert.set(person.first_name,TEST_STRING_VALUE); // выставляем значение как параметр
        insert.set(person.last_name,TEST_STRING_VALUE2); // выставляем значение как параметр
        insert.set(person.birth_date,TEST_DATE_VALUE1); // выставляем значение как параметр
        insert.set(person.person_type_id, ValueExpression.value(TEST_SHORT_VALUE)); // выставляем значение как значение

        String sql = insert.getSQL(); // получаем SQL-строку
        Object[] values = insert.getValues(); // получаем параметры 


##Использование update 
        Person person = new Person(); // Person - этот класс сгенерировал плагин на остове таблицы
        person.where(person.person_id.eq(ParamExpression.param(TEST_INT_VALUE2))); // фильтр

        Update<Person> update = new PostgresUpdate<Person>(person); // создание экземпляра класса Update 
        update.set(person.person_id, TEST_INT_VALUE); // выставляем значение как параметр
        update.set(person.first_name, TEST_STRING_VALUE); // выставляем значение как параметр

        String sql = update.getSQL(); // получаем SQL-строку
        Object[] values = update.getValues(); // получаем параметры 

##Использование  delete
        Person person = new Person(); // Person - этот класс сгенерировал плагин на остове таблицы
        person.where(person.person_type_id.eq(ParamExpression.param(TEST_SHORT_VALUE)));// фильтр 

        PostgresDelete delete = new PostgresDelete(person);  // создание экземпляра класса PostgresDelete 
        String sql = delete.getSQL(); // получаем SQL-строку
        Object[] values = delete.getValues(); // получаем параметры 


