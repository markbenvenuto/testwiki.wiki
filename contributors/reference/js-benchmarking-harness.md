JS Benchmarking Harness
=======================

This `benchRun` command is designed as a QA baseline performance measurement tool; it is *not* designed to be a "benchmark".

``` sourceCode
db.foo.drop();
db.foo.insert( { _id : 1 } )

ops = [{op: "findOne", ns: "test.foo", query: {_id: 1}},
       {op: "update", ns: "test.foo", query: {_id: 1}, update: {$inc: {x: 1}}}]

for ( var x = 1; x <= 128; x *= 2) {
    res = benchRun( {
        parallel : x ,
        seconds : 5 ,
        ops : ops
    } );
    print( "threads: " + x + "\t queries/sec: " + res.query );
}
```

Dynamic Values
--------------

``` sourceCode
// benchmark updates using the $inc operator
res = benchRun( {
    ops : [ {
        ns : "test.foo" ,
        op : "update" ,
        query : { _id : { "#RAND_INT" : [ 0 , 100 ] } } ,
        update : { $inc : { x : 1 } }
    } ] ,
    parallel : 2 ,
    seconds : 1 ,
    totals : true
} );
print( "threads: 2\t update/sec: " + res.update );
// benchmark inserts with random strings
res = benchRun( {
    ops : [ {
        ns : "test.foo" ,
        op : "insert" ,
        doc : { y : { "#RAND_STRING" : [ 10 ] } }
    } ] ,
    parallel : 2 ,
    seconds : 1 ,
    totals : true
} );
print( "threads: 2\t insert/sec: " + res.insert );
```

Options
-------

Operation Options
-----------------

Dynamic Operators
-----------------

``` sourceCode
{ "#RAND_INT" : [ min , max , <multiplier> ] }
```

-   `[ 0 , 10 , 4 ]` would produce random numbers between `0` and `10` and then multiply by `4`.

``` sourceCode
{ "#RAND_STRING" : [ length ] }
```

-   `[ 3 ]` would produce a string of `3` random characters.

Dynamic operators generate random strings, random ints, etc but don't work in second level objects, just main level.

-   This is fine:

    ``` sourceCode
    var complexDoc3 = { info: "#RAND_STRING": [30] } }
    ```

-   This is only going to insert a value called `"#RAND_STRING"` with an array as a key:

    ``` sourceCode
    var complexDoc3 = { info: { inner_field: { "#RAND_STRING": [30] } } }
    ```

More info:

-   [](http://github.com/mongodb/mongo/blob/master/jstests/core/bench_test1.js)
-   [](http://github.com/mongodb/mongo/blob/master/jstests/core/bench_test2.js)
-   [](http://github.com/mongodb/mongo/blob/master/jstests/core/bench_test3.js)

