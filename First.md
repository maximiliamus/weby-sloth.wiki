Accumulates only the first value of a column.

```php
$sloth = Sloth::from($data)
    ->group('foo', 'baz')
    ->first();
```

<details>
<summary>$sloth->print();</summary>
<pre>
foo     baz
one     1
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
        [baz] => 1
    )
    [1] => Array
    (
        [foo] => two
        [baz] => 4
    )
)
</pre>
</details>
