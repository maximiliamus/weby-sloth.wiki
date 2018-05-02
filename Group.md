Operation also known as "group by".

Separates data into groups, which can be aggregated with provided functions.

### How to list groups

```php
$sloth = Sloth::from($data)
    ->group('foo');
```

<details>
<summary><pre>$sloth->print();</pre></summary>
<pre>
foo
one
two
</pre>
</details>

<details>
<summary>```print_r($sloth->fetch());```</summary>
```
Array
(
    [0] => Array
        (
            [foo] => one
        )
    [1] => Array
        (
            [foo] => two
        )
)
```
</details>

### How to count group rows

```php
$sloth = Sloth::from($data)
    ->group('foo')
    ->count('*');
```

<details>
<summary>```$sloth->print();```</summary>
```
foo     *
one     4
two     5
```
</details>

<details>
<summary>```print_r($sloth->fetch());```</summary>
```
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
```
</details>

### How to count column values

```php
$sloth = Sloth::from($data)
    ->group('foo', 'baz')
    ->count();
```

<details>
<summary>```$sloth->print();```</summary>
```
foo     baz
one     3
two     4
```
</details>

<details>
<summary>```print_r($sloth->fetch());```</summary>
```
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
```
</details>

