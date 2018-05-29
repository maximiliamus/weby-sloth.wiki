Counts the number of rows and values of a column.

### Count Rows

If '*' specified as the function parameter the number of rows is calculated.

```php
$sloth = Sloth::from($data)
    ->group('foo', 'baz')
    ->count(*);
```

<details>
<summary>$sloth->print();</summary>
<pre>
foo     *
one     4
two     5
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
        [*] => 4
    )
    [1] => Array
    (
        [foo] => two
        [*] => 5
    )
)
</pre>
</details>

### Count Values

If nothing is specified as the function parameter the number of non-nullable values is calculated.

```php
$sloth = Sloth::from($data)
    ->group('foo', 'baz')
    ->count();
```

<details>
<summary>$sloth->print();</summary>
<pre>
foo     baz
one     3
two     4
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
        [baz] => 3
    )
    [1] => Array
    (
        [foo] => two
        [baz] => 4
    )
)
</pre>
</details>
