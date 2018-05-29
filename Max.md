Finds the largest value of a column.

```php
$sloth = Sloth::from($data)
    ->group('foo', 'baz')
    ->max();
```

<details>
<summary>$sloth->print();</summary>
<pre>
foo     baz
one     3
two     7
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
        [baz] => 7
    )
)
</pre>
</details>
