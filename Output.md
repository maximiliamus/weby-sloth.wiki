The output data of Sloth's operation depends on type of the input data. This is the map:

Input data | Output data
--- | ---
Array of indexed arrays | Array of indexed arrays
Array of associative arrays | Array of associative arrays
Array of objects | Array of ArrayObject

### Array Of Indexed Arrays

```php
$result = Sloth::from($data)
    ->group(0, [1, 2])
    ->first(1)
    ->count(2)
    ->fetch();
```

<details>
<summary>print_r($result);</summary>
<pre>
Array
(
    [0] => Array
        (
            [0] => one
            [1] => A
            [2] => 3
        )
    [1] => Array
        (
            [0] => two
            [1] => A
            [2] => 4
        )
)
</pre>
</details>

### Array Of Associative Arrays

Array keys are specified in the operation definition
when input data is an array of associative arrays.

```php
$result = Sloth::from($data)
    ->group('foo', ['bar', 'baz'])
    ->first('bar')
    ->count('baz')
    ->fetch();
```

<details>
<summary>print_r($result);</summary>
<pre>
Array
(
    [0] => Array
        (
            [foo] => one
            [bar] => A
            [baz] => 3
        )
    [1] => Array
        (
            [foo] => two
            [bar] => A
            [baz] => 4
        )
)
</pre>
</details>

### Array Of Objects

Object properties are specified in the operation definition
when input data is an array of objects.

```php
$result = Sloth::from($data)
    ->group('foo', ['bar', 'baz'])
    ->first('bar')
    ->count('baz')
    ->fetch();
```

<details>
<summary>print_r($result);</summary>
<pre>
Array
(
    [0] => ArrayObject Object
        (
            [storage:ArrayObject:private] => Array
                (
                    [foo] => one
                    [bar] => A
                    [baz] => 3
                )
        )
    [1] => ArrayObject Object
        (
            [storage:ArrayObject:private] => Array
                (
                    [foo] => two
                    [bar] => A
                    [baz] => 4
                )
        )
)
</pre>
</details>
