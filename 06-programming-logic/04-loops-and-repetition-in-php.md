# Lesson 4 — Loops and Repetition in PHP

## Purpose
Loops repeat instructions. They are useful for processing collections or repeating work until a condition changes. Every loop needs a sensible stopping rule.

## `while`
```php
$attempts = 0;
while ($attempts < 3) {
    echo "Attempt\n";
    $attempts++;
}
```
The condition is checked before each iteration. The body runs while it is true. If the condition is false initially, a `while` body runs zero times.

## `do...while`
```php
$attempts = 0;
do {
    echo "Attempt\n";
    $attempts++;
} while ($attempts < 3);
```
The condition is checked after the body, so it executes at least once.

## `for`
```php
for ($i = 0; $i < 3; $i++) {
    echo $i . "\n";
}
```
The three parts are initialisation (`$i = 0`), condition (`$i < 3`) and update (`$i++`). Output is 0, 1, 2.

## `foreach`
Use `foreach` to process array elements:
```php
$services = ["Consultation", "Laboratory", "Pharmacy"];
foreach ($services as $service) {
    echo $service . "\n";
}
```
For keys and values:
```php
$prices = ["Consultation" => 5000, "Laboratory" => 8000];
foreach ($prices as $service => $price) {
    echo $service . ": " . $price . "\n";
}
```

## `break` and `continue`
`break` exits the current loop. `continue` skips the rest of the current iteration and proceeds to the next one.

## Conditional counting
```php
$appointments = [
    ["patient" => "John", "status" => "Confirmed"],
    ["patient" => "Mary", "status" => "Pending"],
    ["patient" => "David", "status" => "Confirmed"],
];

$count = 0;
foreach ($appointments as $appointment) {
    if ($appointment["status"] === "Confirmed") {
        $count++;
    }
}
echo $count; // 2
```
The loop processes every record; the condition determines when the counter increases.

## Choosing a loop
- `while`: repeat while a condition holds; number of iterations may be unknown.
- `do...while`: body must run at least once.
- `for`: counter-controlled or known iteration pattern.
- `foreach`: visit array values or key/value pairs.

## Common mistakes
- Forgetting to update a `while` loop's state.
- Using the wrong boundary operator and causing an off-by-one error.
- Confusing `break` and `continue`.
- Assuming `while` always runs once.
- Using a counter loop where `foreach` communicates intent better.

## Practice
1. How many times does the example `while` loop run?
2. Which loop always executes at least once?
3. What does `for ($i = 1; $i <= 3; $i++) { echo $i; }` output?
4. Explain `break` versus `continue`.
5. Which loop is usually clearest for traversing an array?
6. If two of four records are confirmed, what should a conditional counter return?

## Summary
Loops automate repetition. Track the condition, changing state and stopping point. Combining loops with conditions enables selection, counting and processing.
