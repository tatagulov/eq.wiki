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