Although this project is written in Java, it was projected to be easily adopted by any JVM language. You don't need a clojure library or wrapper to work with jsonbox on clojure, just follow the steps:

1. Set jsonbox library as a dependency in your project. If you are using Leiningen, this goes in your `project.clj` file:
```clojure
[io.jsonbox/jsonbox "1.0.3"]
```

2. Import jsonbox library in your code namespace:
```clojure
(:import [io.jsonbox JsonBoxStorage])
```

3. Create a variable for jsonbox instance:
```clojure
(def jsonbox-storage (JsonBoxStorage. "clojurebox0000000000"))
```

4. Now you can use any [function from the documentation](https://github.com/leonardiwagner/jsonbox-java#functions), example:
```clojure
(def json "{\"name\": \"John\", \"age\": 27}")
(.create jsonbox-storage json)
```

### Recommendations
You probably won't work with JSON plain strings in real life, so you can use a clojure JSON parsing library such as [data.json](https://github.com/clojure/data.json#datajson), example:

```clojure
(ns jsonbox-example.core
  (:import [io.jsonbox JsonBoxStorage])
  (:require [clojure.data.json :as json]))

(def jsonbox-storage (JsonBoxStorage. "clojurebox0000000000"))

(def json (json/write-str {:name "John" :age 28}))

(->
    (.create jsonbox-storage json) ;jsonbox return a json string result
    (json/read-str :key-fn keyword) ;convert string result to a clojure map
    (:_createdOn) ;extract a value from result 
    (println)))
```
```
