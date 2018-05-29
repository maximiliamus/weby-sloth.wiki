Calculates the total sum of a numeric column.

```php
$sloth = Sloth::from($data)
    ->group('foo', 'baz')
    ->sum();
```

<details>
<summary>$sloth->print();</summary>
<pre>
foo     baz
one     6
two     22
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
        [baz] => 6
    )
    [1] => Array
    (
        [foo] => two
        [baz] => 22
    )
)
</pre>
</details>
