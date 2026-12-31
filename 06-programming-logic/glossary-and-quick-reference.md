# Milestone 6 — Glossary and Quick Reference

## Glossary
| Term | Meaning |
|---|---|
| Algorithm | Ordered method for solving a problem. |
| Argument | Value supplied to a function call. |
| Array | PHP ordered map of key/value elements. |
| Associative array | Array using descriptive keys, commonly strings. |
| Boolean | `true` or `false`. |
| Condition | Expression used to select a path or control repetition. |
| Concatenation | Joining strings using `.` in PHP. |
| Data type | Kind of value held by a variable. |
| Expression | Code that evaluates to a value. |
| Function | Named reusable block of code. |
| Indexed array | Array commonly accessed by numeric keys. |
| Iteration | One pass through a loop body. |
| Loop | Structure that repeats instructions. |
| Operand | Value an operator acts on. |
| Operator | Symbol or keyword that performs an operation. |
| Parameter | Variable declared to receive an argument. |
| Pseudocode | Language-independent description of an algorithm. |
| Return value | Value sent from a function to its caller. |
| Scope | Where a variable is accessible. |
| Statement | Instruction executed by a program. |
| String | Text data. |
| Validation | Checking data against defined rules. |

## Operators
```php
+ - * / % **          // arithmetic
= += -= *= /=         // assignment
== === != !==         // equality
> < >= <=             // ordering
&& || ! xor           // logic
. .=                  // string concatenation
++ --                 // increment/decrement
```

## Control flow
```php
if ($condition) {
    // true path
} elseif ($otherCondition) {
    // alternative
} else {
    // fallback
}
```
```php
while ($condition) { /* repeat while true */ }
do { /* runs at least once */ } while ($condition);
for ($i = 0; $i < 3; $i++) { /* counter loop */ }
foreach ($items as $item) { /* each value */ }
```

## Functions
```php
function calculate(int $price, int $quantity = 1): int
{
    return $price * $quantity;
}
$total = calculate(5000, 2);
```

## Arrays
```php
$indexed = ["John", "Mary"];
$record = ["name" => "Mary", "status" => "Pending"];
$indexed[] = "David";
$record["status"] = "Confirmed";
$count = count($indexed);
$found = in_array("Mary", $indexed, true);
$hasKey = array_key_exists("name", $record);
```

## Strings
```php
strlen($text);                       // bytes
mb_strlen($text, "UTF-8");           // characters, with mbstring
trim($text);                         // remove edge whitespace
strtolower($text);                   // lowercase
strtoupper($text);                   // uppercase
ucfirst($text);                      // uppercase first character
str_contains($text, "part");         // substring present? PHP 8+
str_replace("old", "new", $text);    // replace
substr($text, 0, 3);                 // extract byte-based portion
explode(",", $text);                 // string to array
implode(", ", $items);               // array to string
(string) $value;                     // cast to string
strcasecmp($a, $b);                  // 0 means case-insensitive equality
```

## Essential distinctions
- `=` assigns; `===` compares strictly.
- `echo` displays; `return` sends a value to the caller.
- Parameter is declared; argument is supplied.
- `&&` requires both; `||` requires at least one.
- `break` exits; `continue` skips the current iteration.
- `while` may run zero times; `do...while` runs at least once.
- A loop repeats; a condition selects.
- `unset()` removes an element; `array_values()` reindexes.
- `strlen()` counts bytes; `mb_strlen()` counts characters for multibyte text.
- `explode()` splits; `implode()` joins.
- A validation message does not prove a real-world operation was completed.
