# Lesson 6 — Arrays in PHP

## Purpose
An array stores multiple values in one variable. PHP arrays are ordered maps: each element has a key, which may be an integer or a string.

## Indexed arrays
```php
$doctors = ["John", "Michael", "Sarah"];
echo $doctors[0]; // John
echo $doctors[2]; // Sarah
```
Indexes commonly begin at zero: first item 0, second 1, third 2.

## Add, modify and remove
```php
$services = ["Consultation", "Laboratory"];
$services[1] = "Pharmacy"; // modify
$services[] = "Imaging";   // append
unset($services[0]);       // remove key 0
```
`unset()` does not automatically reindex remaining numeric keys. Use `array_values()` when a new sequential index sequence is required.

## Associative arrays
```php
$doctor = [
    "name" => "Michael",
    "specialty" => "Cardiology",
];

echo $doctor["name"];
echo $doctor["specialty"];

$doctor["active"] = true; // add
$doctor["specialty"] = "Neurology"; // modify
unset($doctor["active"]); // remove
```
Descriptive keys can make records easier to understand.

## Multidimensional arrays
An array may contain other arrays:
```php
$appointments = [
    ["patient" => "John", "status" => "Pending"],
    ["patient" => "Mary", "status" => "Confirmed"],
];

echo $appointments[1]["status"]; // Confirmed
```
Select an outer element first, then access a key in the inner array.

## Useful functions
```php
count($services); // number of elements
in_array("Laboratory", $services, true); // strict membership check
array_key_exists("room", $doctor); // key exists, even if value is null
```
`isset($array["room"])` is false when the key is missing or its value is null. `array_key_exists()` is true when the key exists even if its value is null.

## Iteration
Values:
```php
foreach ($services as $service) {
    echo $service;
}
```
Keys and values:
```php
foreach ($doctor as $key => $value) {
    echo $key . ": " . $value;
}
```
For records, combine `foreach` with a condition to select matching elements.

## Common mistakes
- Forgetting zero-based indexes.
- Accessing keys that do not exist.
- Confusing keys and values.
- Assuming `unset()` reindexes numeric keys.
- Confusing element count with the highest numeric key.
- Omitting strict comparison when membership should be type-sensitive.

## Practice
1. What is `$doctors[2]` in the example?
2. How do you append `"Imaging"`?
3. What does `unset($numbers[1])` do?
4. How do you access the status of the second appointment?
5. What does `count()` return?
6. Explain `array_key_exists()` versus `isset()` for a null-valued key.
7. In `foreach ($doctor as $key => $value)`, what do the variables represent?

## Summary
Use indexed arrays for position-based collections and associative arrays for named fields. Multidimensional arrays model grouped records. Iteration and conditions process the elements relevant to a task.
