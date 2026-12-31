# Lesson 5 — Functions in PHP

## Purpose
A function is a named, reusable block of code with a responsibility. Functions reduce duplication and make programs easier to organise, understand and verify.

## Definition and call
```php
function greet(): void
{
    echo "Welcome";
}

greet();
```
Defining a function does not run it. Calling it runs its body.

## Parameters and arguments
A **parameter** is declared in the function definition; an **argument** is supplied in the call.
```php
function greetPatient(string $name): void
{
    echo "Welcome, " . $name;
}

greetPatient("Mary");
```
`$name` is the parameter; `"Mary"` is the argument. Positional arguments correspond to parameters by order.

## `echo` and `return`
`echo` displays output. `return` sends a value back to the caller and ends the function.
```php
function calculateTotal(int $price, int $quantity): int
{
    return $price * $quantity;
}

$total = calculateTotal(2000, 2);
echo $total; // 4000
```
A returned value can be stored, compared, passed to another function or used in an expression. It is not displayed automatically.

## Type declarations
```php
function calculateFee(int $amount, float $rate): float
{
    return $amount * $rate;
}
```
Parameter types describe expected inputs; the return type describes the function's result. `void` indicates no returned value. `declare(strict_types=1);` can enable stricter scalar type handling for calls from that file and must appear at the beginning of the file before other executable statements. Type declarations do not replace business-rule validation.

## Default parameters
```php
function calculatePayment(float $price, int $quantity = 2): float
{
    return $price * $quantity;
}

echo calculatePayment(3500);    // 7000
echo calculatePayment(3500, 3); // 10500
```
When the caller omits the optional argument, the default is used. Required parameters should normally precede optional parameters.

## Scope
Variables declared inside a function are local to it unless other scope mechanisms are used. Prefer passing needed values as parameters instead of relying on global state.

## One responsibility per function
```php
function isValidName(string $name): bool
{
    return strlen(trim($name)) >= 3;
}
```
This function checks one rule and returns a Boolean. A clear function name, inputs and return type help explain its purpose.

## Common mistakes
- Defining but never calling a function.
- Confusing parameters and arguments.
- Expecting `echo` to provide a reusable result.
- Expecting `return` to display output.
- Supplying arguments in the wrong order.
- Assuming local variables are available outside their function.
- Writing code after `return` and expecting it to run.
- Giving one function unrelated responsibilities.

## Practice
1. Identify the parameter and argument in `greetPatient("Mary")`.
2. What does `calculateTotal(2000, 2)` return?
3. Explain `echo` versus `return`.
4. What is a default parameter?
5. Why pass values as parameters rather than use global variables?
6. What does a `: bool` return type communicate?

## Summary
Functions package behaviour behind names and inputs. Parameters receive information, return values provide results, and focused responsibilities make code easier to reuse and verify.
