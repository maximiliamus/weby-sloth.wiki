## "Group" operation

Separates data into groups, which can be aggregated with provided functions.
Operation also known as "group by".

### Group list

```php
$result = Sloth::from($data)
    ->group('foo')
    ->print()
    ->fetch();

// Outputs:
// foo
// one
// two

print_r($result);

// Outputs:
// Array
// (
//     [0] => Array
//         (
//             [foo] => one
//         )
// 
//     [1] => Array
//         (
//             [foo] => two
//         )
// )