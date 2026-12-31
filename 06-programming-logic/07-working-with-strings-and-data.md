# Lesson 7 — Working with Strings and Data

## Purpose
Strings represent text. Programs often need to clean, inspect, compare, split, combine or validate text received from users or other systems.

## String versus number
```php
$age = 25;      // integer
$phone = "25";  // string
```
A phone number is generally text because arithmetic is not normally performed on it and leading zeros may matter.

## Length: bytes and characters
`strlen()` returns bytes:
```php
strlen("Michael"); // 7
```
For UTF-8 text where characters may use multiple bytes, `mb_strlen()` counts characters when the mbstring extension is available:
```php
mb_strlen("café", "UTF-8");
```
Choose the function that matches the rule being implemented.

## Case conversion
```php
strtolower("CONFIRMED"); // "confirmed"
strtoupper("john");      // "JOHN"
ucfirst("john");         // "John"
```
For full Unicode-aware case conversion, use the relevant multibyte functions when needed.

## Trimming
```php
$name = trim("   Mary   "); // "Mary"
```
`trim()` removes whitespace at both ends; `ltrim()` removes from the beginning; `rtrim()` removes from the end. These functions do not remove spaces between words.

## Searching
```php
$email = "patient@example.com";

if (str_contains($email, "@")) {
    echo "Contains @";
}
```
`str_contains()` is available in PHP 8+. It checks for a substring; it does not fully validate an email address.

## Replacing
```php
$status = "Appointment Pending";
$result = str_replace("Pending", "Confirmed", $status);
```
The result is `"Appointment Confirmed"`; the original is unchanged unless the return value is assigned back:
```php
$status = str_replace("Pending", "Confirmed", $status);
```

## Extracting
```php
substr("Consultation", 0, 4); // "Cons"
```
The second argument is the starting byte offset and the third is the requested length. For multibyte text, use `mb_substr()` where appropriate.

## Concatenating
The dot (`.`) joins strings; `.=` appends to an existing string.
```php
$message = "Mary" . " booked " . "Consultation";
$message .= " today";
```

## Converting to a string
```php
$number = 250;
$result = (string) $number; // or strval($number)
echo gettype($result); // string
```

## Comparing
Strict string comparison is case-sensitive:
```php
"pending" === "Pending"; // false
```
`strcasecmp($a, $b)` returns zero when strings match without regard to case:
```php
if (strcasecmp($status, "Pending") === 0) {
    echo "Status matches";
}
```
Normalise only when the business rule says case and surrounding whitespace should be ignored:
```php
$status = strtolower(trim($status));
```

## Splitting and joining
```php
$names = "John,Mary,David";
$patients = explode(",", $names);
echo $patients[1]; // Mary

echo implode(", ", $patients); // John, Mary, David
```
`explode()` returns an array; `implode()` joins array elements into a string.

## Length checks are not full security checks
```php
if (strlen($password) >= 8) {
    echo "Length requirement met";
}
```
This checks length only. It does not prove password strength. Real password handling requires secure password hashing and sound authentication design.

## Common mistakes
- Treating numeric-looking text as an integer.
- Assuming `strlen()` always equals visible character count.
- Expecting `trim()` to remove internal spaces.
- Treating an `@` check as complete email validation.
- Forgetting `str_replace()` returns a value.
- Confusing `substr()` offset and length.
- Assuming strict comparison ignores case.
- Forgetting `explode()` creates an array.

## Practice
1. What does `trim("  Mary  ")` return?
2. What does `strtolower("CONFIRMED")` return?
3. What does `substr("Consultation", 0, 4)` return?
4. What array does `explode(",", "John,Mary")` produce?
5. Explain `strlen()` versus `mb_strlen()`.
6. Why is `"pending" === "Pending"` false?
7. What does `implode(", ", ["John", "Mary"])` return?
8. Why is checking for `@` insufficient to validate an email?

## Summary
Strings can be inspected and transformed. Choose functions according to the exact operation and distinguish simple text checks from complete validation.
