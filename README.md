

## How to Run the Application

Added exec plugin config so Maven knows your entry point.

**pom.xml**: added exec-maven-plugin with mainClass=com.luxoft.flights.FlightsApplication and classpathScope=runtime.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.7</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>
    <groupId>com.luxoft</groupId>
    <artifactId>flights</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>flights</name>
    <description>flights</description>
    <properties>
        <java.version>17</java.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>

    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>exec-maven-plugin</artifactId>
                <version>3.1.0</version>
                <configuration>
                    <mainClass>com.luxoft.flights.FlightsApplication</mainClass>
                    <classpathScope>runtime</classpathScope>
                </configuration>
            </plugin>
        </plugins>
    </build>

</project>
```

You can now run the app with the simple **mvn exec:java** (or **mvn spring-boot:run** if you prefer).

If the Jansi/Unsafe warnings bother you, set **MAVEN_OPTS="--enable-native-access=ALL-UNNAMED"**, otherwise they’re harmless.

<img width="864" height="583" alt="image" src="https://github.com/user-attachments/assets/a13757a1-fa83-437f-bde2-8fd9a77457eb" />


