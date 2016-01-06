EasyQuery this sql generator for java.

First we need to generate classes.
For this purpose uses a Maven plugin

         <plugin>
                <groupId>io.github.tatagulov</groupId>
                <artifactId>eq-gen</artifactId>
                <version>1.0-SNAPSHOT</version>
                <executions>
                    <execution>
                        <phase>generate-sources</phase>
                        <goals>
                            <goal>generate</goal>
                        </goals>
                    </execution>
                </executions>
                <configuration>
                    <driver>org.postgresql.Driver</driver>
                    <url>jdbc:postgresql://localhost:5432/postgres</url>
                    <userName>postgres</userName>
                    <password>postgres</password>
                    <targetFolder>${generated.class.directory}</targetFolder>
                    <packageName>io.github.tatagulov.test.testData.entity</packageName>
                    <schemaPattern>public</schemaPattern>
                    <dbName>db</dbName>
                    <extractorClassName>io.github.tatagulov.eq.metadata.metadata.JDBCDatabaseExtractor</extractorClassName>
                </configuration>
                <dependencies>
                    <dependency>
                        <groupId>org.postgresql</groupId>
                        <artifactId>postgresql</artifactId>
                        <version>9.3-1102-jdbc41</version>
                    </dependency>
                </dependencies>
            </plugin>
driver, url, userName, password - jdbc params <br>
targetFolder - folder for generated classes<br>
packageName - generated classes package name<br>
schemaPattern - schema filter<br>
dbName - you database name (use any name)<br>
extractorClassName - class for metadata extraction (use io.github.tatagulov.eq.metadata.metadata.JDBCDatabaseExtractor)<br>

***
##Use select 
        Person person = new Person(); // Person is generated class for person table
        person.where(person.person_id.eq(ParamExpression.param(TEST_INT_VALUE))); // this filter for person

        Select select = new PostgresSelect(); // create select instance
        select.select(person.last_name);  // select field
        select.select(person.first_name); // select field

        String sql = select.getSQL(); // get select sql string 
        Object[] values = select.getValues(); // get filter params

##execute query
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

        // or use spring JDBCTempate
        jdbcTemplate.query(select.getSQL(), select.getValues(), new RowMapper<PojoClass>() {
            @Override
            public PojoClass mapRow(ResultSet resultSet, int i) throws SQLException {
                 ...
            }
        });

##Use Insert 

        Person person = new Person();  // Person is generated class for person table
        Insert<Person> insert = new PostgresInsert<Person>(person); // create Insert instance
        insert.set(person.person_id,TEST_INT_VALUE); // set new value as param
        insert.set(person.first_name,TEST_STRING_VALUE); // set new value as param
        insert.set(person.last_name,TEST_STRING_VALUE2); // set new value as param
        insert.set(person.birth_date,TEST_DATE_VALUE1); // set new value as param
        insert.set(person.person_type_id, ValueExpression.value(TEST_SHORT_VALUE)); // set new value as static value

        String sql = insert.getSQL(); // get insert sql string 
        Object[] values = insert.getValues(); // get insert params


##Use update 
        Person person = new Person(); // Person is generated class for person table
        person.where(person.person_id.eq(ParamExpression.param(TEST_INT_VALUE2))); // fiter for update rows

        Update<Person> update = new PostgresUpdate<Person>(person); // create update instance 
        update.set(person.person_id, TEST_INT_VALUE); // set new value 
        update.set(person.first_name, TEST_STRING_VALUE); // set new value 

        String sql = update.getSQL(); // get update sql string 
        Object[] values = update.getValues(); // get filter and update params

##Use delete
        Person person = new Person(); // Person is generated class for person table
        person.where(person.person_type_id.eq(ParamExpression.param(TEST_SHORT_VALUE)));// fiter for delete rows

        PostgresDelete delete = new PostgresDelete(person);  // create delete instance 
        String sql = delete.getSQL(); // get delete sql string 
        Object[] values = delete.getValues(); // get filter params
