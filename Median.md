Calculates the median which is the numerical value separating 
the higher half of the values of a column, from the lower half.

```php
$sloth = Sloth::from($data)
    ->group('foo', 'baz')
    ->median();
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
