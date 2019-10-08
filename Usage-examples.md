### 1. Add jsonbox library in your project dependencies. If you are using Gradle, Scala or Kotlin [see their dependency script here](https://search.maven.org/artifact/io.jsonbox/jsonbox), for Clojure we have  [an exclusive guide here](https://github.com/leonardiwagner/jsonbox-java/wiki/Clojure-Usage).

Example using Maven, add jsonbox in your `pom.xml`:

```xml
<dependency>
  <groupId>io.jsonbox</groupId>
  <artifactId>jsonbox</artifactId>
  <version>0.0.2</version>
</dependency>
```

### 2. Import jsonbox in your code:

```java
import io.jsonbox.JsonBoxStorage;
```

### 3. Create an instance for `JsonBoxStorage`:
```java
JsonBoxStorage storage = new JsonBoxStorage("examplebox0000000000");
```

### 4. Now you can use [any function from the documentation](https://github.com/leonardiwagner/jsonbox-java#functions), to create, read, update and delete records in your store or collection, see examples:

#### Creating an new record:
```java
String result = storage.create("{\"name\": \"john\", \"age\" : 27}");
```

#### Reading all records (limit: 1000):
```java
String result = storage.read();
```

#### Reading records with pagination:
```java
int pageSize = 10;
String firstPage = storage.read(0, pageSize);
String secondPage = storage.read(pageSize, pageSize);
String thirdPage = storage.read(pageSize * 2, pageSize)
```

#### Reading with filters:
```java
String namesStartingWithJ = storage.readFiltering("name:j*");
String namesContainingA = storage.readFiltering("name:*a*");
String ageLessThan35 = storage.readFiltering("age:<35");
String nameAndAgeFiltering = storage.readFiltering("name:*a*,age:<35");

String filteringAndPagination = storage.read(5, 10,"age:<35",age:<35");
```

#### Reading with sorting
```java
String sortedResultByName = storage.readSorting("name");
String sortedResultByNameDescending = storage.readSorting("-name");

String paginationAndSorting = storage.read(5, 10, null, "-name");

String paginationAndFilterAndSorting = storage.read(5, 10, "age:<35", "-name");
```

#### Updating a record
```java
String recordId = "0000000000";
String newRecord = "{\"name\": \"john\", \"age\" : 27}";
String result = storage.update(recordId, newRecord);
```

#### Deleting a record
```java
String recordId = "0000000000";
String result = storage.delete(recordId);
```

#### Deleting multiple records using a filter
```java
String recordId = "0000000000";
String result = storage.deleteFiltering("age:<35");
```

### 5. Parsing JSON
These are basic examples, to use with a JSON parsing library [please check this guide](https://github.com/leonardiwagner/jsonbox-java/wiki/Usage-examples-with-JSON-parsing).