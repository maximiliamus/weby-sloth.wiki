Operation also known as "pivot table".

Reshapes data based on column values.
Uses unique values from specified groups and columns to form axes of the resulting data table.

Applied aggregates will be in cells of the resulting data table.

```php
$sloth = Sloth::from($data)
    ->pivot('foo', 'bar', 'baz')
    ->count();
```

<details>
<summary>$sloth->print();</summary>
<pre>
foo     A       B       C       D
one     1       1       1       
two     1       1       1       1
</pre>
</details>

<details>
<summary>print_r($sloth->fetch());</summary>
<pre>
Array
(
    [0] => Array
        (
            [foo] => one
            [A] => 1
            [B] => 2
            [C] => 3
            [D] =>
        )
    [1] => Array
        (
            [foo] => two
            [A] => 4
            [B] => 5
            [C] => 6
            [D] => 7
        )
)
</pre>
</details>

<br/>

If operation is called without any agregates, then [First](First) agregate is applied by default.

```php
$sloth = Sloth::from($data)
    ->pivot('foo', 'bar', 'baz');
```

<details>
<summary>$sloth->print();</summary>
<pre>
foo     A       B       C       D
one     1       2       3       
two     4       5       6       7
</pre>
</details>

<details>
<summary>print_r($sloth->fetch());</summary>
<pre>
Array
(
    [0] => Array
        (
            [foo] => one
            [A] => 1
            [B] => 2
            [C] => 3
            [D] =>
        )
    [1] => Array
        (
            [foo] => two
            [A] => 4
            [B] => 5
            [C] => 6
            [D] => 7
        )
)
</pre>
</details>
