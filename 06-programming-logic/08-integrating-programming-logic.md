# Lesson 8 — Integrating Programming Logic into Complete PHP Solutions

## Purpose
Real programs combine variables, operators, conditions, loops, functions, arrays and strings. The central skill is translating a requirement into responsibilities and implementing them in a clear order.

## Start with the problem
Example: accept an appointment request only if the patient's name is valid and the requested service is available.

Identify:
- Inputs: patient name, requested service and available services.
- Rules: name has at least three characters after trimming; requested service exists in the list.
- Success output: a request confirmation.
- Failure outputs: a clear reason for rejection.

## Represent the data
```php
$availableServices = ["Consultation", "Laboratory", "Pharmacy"];
$patientName = " Mary ";
$requestedService = "Consultation";
```

## Define focused functions
```php
function isValidName(string $name): bool
{
    return strlen(trim($name)) >= 3;
}

function isServiceAvailable(string $service, array $services): bool
{
    return in_array($service, $services, true);
}
```
Each function has one responsibility and returns a Boolean result.

## Sequence the decisions
```php
function bookAppointment(
    string $patient,
    string $service,
    array $availableServices
): string {
    $patient = trim($patient);

    if (!isValidName($patient)) {
        return "Invalid patient name";
    }

    if (!isServiceAvailable($service, $availableServices)) {
        return "Service unavailable";
    }

    return $patient . " successfully requested " . $service;
}
```
The order is deliberate: clean the name, validate it, check the service, and only then return a success message.

Call the function:
```php
$services = ["Consultation", "Laboratory", "Pharmacy"];

$result = bookAppointment(" Mary ", "Consultation", $services);
echo $result;
```
Output: `Mary successfully requested Consultation`.

This example validates a request; it does not actually reserve a slot, write a database record or prevent a conflict. A real booking system needs those additional responsibilities and failure handling.

## Process a collection
```php
$appointments = [
    ["patient" => "John", "status" => "Pending"],
    ["patient" => "Mary", "status" => "Confirmed"],
    ["patient" => "David", "status" => "Confirmed"],
    ["patient" => "Sarah", "status" => "Cancelled"],
];

function getConfirmedPatients(array $appointments): array
{
    $confirmed = [];

    foreach ($appointments as $appointment) {
        if ($appointment["status"] === "Confirmed") {
            $confirmed[] = $appointment["patient"];
        }
    }

    return $confirmed;
}

$result = getConfirmedPatients($appointments);
echo count($result); // 2
```
This combines associative records, iteration, strict comparison, appending to an array, a function return and counting.

## Correctness and edge cases
| Situation | Expected behaviour |
|---|---|
| Valid name and available service | Accept request |
| Name too short | Reject with name error |
| Name has surrounding spaces | Trim before applying length rule |
| Unknown service | Reject with service error |
| Empty service name | Reject as unavailable |
| Empty appointment collection | Return empty result; count is 0 |
| No confirmed appointments | Return empty confirmed-patients array |

A production system must also consider malformed data, duplicate requests, time-slot conflicts, authorisation, persistence and storage failures.

## Reusable reasoning method
1. State the problem and expected outcome.
2. Identify inputs, types and constraints.
3. Break the problem into responsibilities.
4. Write the rules in ordinary language.
5. Decide the order of operations.
6. Use functions for clear responsibilities.
7. Identify success and failure paths.
8. Predict normal, boundary and invalid cases.
9. Implement the algorithm.
10. Verify the result against the requirement.

## Common mistakes
- Coding before understanding the requirement.
- Putting unrelated responsibilities into one large function.
- Validating after relying on data.
- Returning success before required checks pass.
- Confusing a validation message with a completed real-world operation.
- Testing only the successful path.
- Ignoring empty collections, missing keys and unexpected values.

## Practice
1. Why trim the name before checking its length?
2. Why return a Boolean from `isServiceAvailable()`?
3. What does the `foreach` loop do in `getConfirmedPatients()`?
4. Why return an array rather than a count?
5. Name three edge cases.
6. Distinguish validating a request from reserving a slot.
7. Write pseudocode for counting completed appointments.

## Summary
A complete solution is an organised sequence of smaller operations. Good programming logic makes inputs, rules, decisions, repetition, outputs and failure paths explicit.
