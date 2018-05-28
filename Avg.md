Calculates the average value of a numeric column.

```php
$sloth = Sloth::from($data)
    ->group('foo', 'baz')
    ->avg();
```

<details>
<summary>$sloth->print();</summary>
<pre>
foo     baz
one     2
two     5.5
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
        [baz] => 2
    )
    [1] => Array
    (
        [foo] => two
        [baz] => 5.5
    )
)
</pre>
</details>
