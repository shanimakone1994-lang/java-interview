# 22. Senior Java Stream Coding Interview Questions (Java 8)

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

This practice set focuses on coding problems and design follow-ups suitable for experienced Java developers. It uses **Java 8 APIs only**: no `List.of`, `Stream.toList`, records, or newer language syntax. The 48 questions are examples of common interview patterns, not a claim that one document can contain every possible interview question.

For Stream API concepts and semantics, see the [Stream API interview guide](08-stream-api.md). For the broader learning path, see the [topic index](../topic-index.md).

## Shared example model

Assume this Java 8-style model is available for employee examples:

```java
public class Employee {
    private final long id;
    private final String name;
    private final String department;
    private final int age;
    private final long salary;

    public Employee(long id, String name, String department, int age, long salary) {
        this.id = id;
        this.name = name;
        this.department = department;
        this.age = age;
        this.salary = salary;
    }

    public long getId() { return id; }
    public String getName() { return name; }
    public String getDepartment() { return department; }
    public int getAge() { return age; }
    public long getSalary() { return salary; }
}
```

Typical imports used below:

```java
import java.util.*;
import java.util.function.*;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.stream.*;
```

## A. Lists, grouping, and ranking

### 1. Find the second-highest distinct salary

**Question:** Given a list of employees, return the second-highest *distinct* salary. What should happen when there are fewer than two distinct salaries?

```java
Optional<Long> secondHighestSalary = employees.stream()
        .map(Employee::getSalary)
        .distinct()
        .sorted(Comparator.reverseOrder())
        .skip(1)
        .findFirst();
```

`Optional.empty()` represents an input with fewer than two distinct salaries. Sorting costs $O(n\log n)$ time and $O(n)$ intermediate storage. For a very large input, a one-pass loop maintaining the top two distinct values can use $O(1)$ extra space; explain that trade-off in a senior interview.

### 2. Find the highest-paid employee in each department

```java
Map<String, Optional<Employee>> highestByDepartment = employees.stream()
        .collect(Collectors.groupingBy(
                Employee::getDepartment,
                Collectors.maxBy(Comparator.comparingLong(Employee::getSalary))));
```

The downstream collector returns an `Optional` because `maxBy` may receive no values. Grouping all employees requires memory proportional to the grouped results. If the desired output is only one employee per department and the input is enormous, discuss a one-pass map reduction instead.

### 3. Get the top three paid employees per department

```java
Map<String, List<Employee>> topThreeByDepartment = employees.stream()
        .collect(Collectors.groupingBy(Employee::getDepartment))
        .entrySet()
        .stream()
        .collect(Collectors.toMap(
                Map.Entry::getKey,
                entry -> entry.getValue().stream()
                        .sorted(Comparator.comparingLong(Employee::getSalary).reversed())
                        .limit(3)
                        .collect(Collectors.toList())));
```

This is readable but sorts every department group. Mention tie policy: this returns at most three employees, and equal salaries may be cut at the boundary. If all employees tied for third place must be included, the problem requires a different ranking definition.

### 4. Count employees by department

```java
Map<String, Long> employeeCountByDepartment = employees.stream()
        .collect(Collectors.groupingBy(
                Employee::getDepartment,
                Collectors.counting()));
```

`counting()` returns `Long`. If department keys can be null, decide how to normalize or represent that case: `groupingBy` does not accept a null classifier result in the common JDK implementation.

### 5. Calculate average salary by department

```java
Map<String, Double> averageSalaryByDepartment = employees.stream()
        .collect(Collectors.groupingBy(
                Employee::getDepartment,
                Collectors.averagingLong(Employee::getSalary)));
```

The result uses `double`. For financial calculations, define rounding and precision requirements explicitly; `double` may not be suitable for currency.

### 6. Partition employees into adults and minors

```java
Map<Boolean, List<Employee>> byAdult = employees.stream()
        .collect(Collectors.partitioningBy(employee -> employee.getAge() >= 18));

List<Employee> adults = byAdult.get(Boolean.TRUE);
List<Employee> minors = byAdult.get(Boolean.FALSE);
```

Unlike grouping, partitioning always creates both boolean buckets, even if one side is empty.

### 7. Find employees whose salary is above their department average

```java
Map<String, Double> averageByDepartment = employees.stream()
        .collect(Collectors.groupingBy(
                Employee::getDepartment,
                Collectors.averagingLong(Employee::getSalary)));

List<Employee> aboveDepartmentAverage = employees.stream()
        .filter(employee -> employee.getSalary() >
                averageByDepartment.get(employee.getDepartment()))
        .collect(Collectors.toList());
```

This makes two passes and stores one aggregate per department. State assumptions about null departments and empty input. In distributed or database-backed data, pushing aggregation into SQL may be more efficient than loading every row into memory.

### 8. Sort a map by value, descending

```java
Map<String, Long> sortedByCount = counts.entrySet().stream()
        .sorted(Map.Entry.<String, Long>comparingByValue().reversed()
                .thenComparing(Map.Entry.comparingByKey()))
        .collect(Collectors.toMap(
                Map.Entry::getKey,
                Map.Entry::getValue,
                (left, right) -> left,
                LinkedHashMap::new));
```

A normal `HashMap` does not retain encounter order, so use `LinkedHashMap` for the sorted result. The key comparator provides deterministic ordering when values tie.

### 9. Return the three most frequent words

Assume `words` contains normalized, non-null strings:

```java
Map<String, Long> frequency = words.stream()
        .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));

List<String> topThreeWords = frequency.entrySet().stream()
        .sorted(Map.Entry.<String, Long>comparingByValue().reversed()
                .thenComparing(Map.Entry.comparingByKey()))
        .limit(3)
        .map(Map.Entry::getKey)
        .collect(Collectors.toList());
```

Ask about case folding, punctuation, nulls, and tie-breaking before coding. This approach stores one entry per distinct word and sorts all distinct words; a bounded heap can reduce ranking cost for very large cardinality.

## B. Maps, duplicates, and strings

### 10. Convert employees to a map keyed by ID

```java
Map<Long, Employee> employeeById = employees.stream()
        .collect(Collectors.toMap(
                Employee::getId,
                Function.identity()));
```

This throws `IllegalStateException` on duplicate IDs. If duplicates are valid, define a merge policy rather than silently dropping an arbitrary value:

```java
Map<Long, Employee> latestById = employees.stream()
        .collect(Collectors.toMap(
                Employee::getId,
                Function.identity(),
                (first, second) -> second));
```

The “latest” policy is only correct if stream order actually represents recency. Otherwise compare an explicit timestamp or reject the duplicate.

### 11. Find duplicate elements in a list

```java
Set<String> seen = new HashSet<String>();
Set<String> duplicates = values.stream()
        .filter(value -> !seen.add(value))
        .collect(Collectors.toSet());
```

This predicate has shared mutable state and is **not safe for parallel streams**. For a reusable, parallel-friendly frequency solution:

```java
Set<String> duplicatesByCount = values.stream()
        .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()))
        .entrySet()
        .stream()
        .filter(entry -> entry.getValue() > 1)
        .map(Map.Entry::getKey)
        .collect(Collectors.toSet());
```

The second approach uses more memory but has no mutation inside the stream predicate.

### 12. Count character frequencies while preserving first-seen order

```java
Map<Character, Long> frequencies = text.chars()
        .mapToObj(value -> (char) value)
        .collect(Collectors.groupingBy(
                Function.identity(),
                LinkedHashMap::new,
                Collectors.counting()));
```

This operates on UTF-16 code units, not full Unicode code points. If supplementary characters matter, use `text.codePoints()` and a `Map<Integer, Long>` instead.

### 13. Find the first non-repeating character

```java
Optional<Character> firstUnique = text.chars()
        .mapToObj(value -> (char) value)
        .collect(Collectors.groupingBy(
                Function.identity(),
                LinkedHashMap::new,
                Collectors.counting()))
        .entrySet()
        .stream()
        .filter(entry -> entry.getValue() == 1L)
        .map(Map.Entry::getKey)
        .findFirst();
```

`LinkedHashMap` preserves first encounter order. The empty result is represented by `Optional.empty()`. Clarify whether “character” means UTF-16 `char`, Unicode code point, or user-perceived grapheme cluster.

### 14. Find the first repeated character

```java
Set<Character> seenCharacters = new HashSet<Character>();
Optional<Character> firstRepeated = text.chars()
        .mapToObj(value -> (char) value)
        .filter(character -> !seenCharacters.add(character))
        .findFirst();
```

This is intentionally sequential because the set is mutable and encounter order determines the answer. A loop is often clearer and avoids creating one boxed `Character` per code unit; be ready to justify choosing a loop over streams.

### 15. Group anagrams

```java
Map<String, List<String>> anagrams = words.stream()
        .collect(Collectors.groupingBy(word -> {
            char[] chars = word.toLowerCase(Locale.ROOT).toCharArray();
            Arrays.sort(chars);
            return new String(chars);
        }));
```

The sorted lowercase characters form a grouping key. Define locale and Unicode normalization behavior; `toLowerCase(Locale.ROOT)` avoids machine-default locale variation but is not full Unicode normalization. Time is roughly $O(n\,k\log k)$ for $n$ words of average length $k$.

### 16. Join non-empty names with commas

```java
String joinedNames = employees.stream()
        .map(Employee::getName)
        .filter(Objects::nonNull)
        .filter(name -> !name.trim().isEmpty())
        .collect(Collectors.joining(", "));
```

If input names may contain surrounding spaces, decide whether to trim the output too. Keep normalization policy explicit rather than hiding business rules inside a collector.

### 17. Find the longest string, handling empty input

```java
Optional<String> longest = words.stream()
        .filter(Objects::nonNull)
        .max(Comparator.comparingInt(String::length));
```

This returns `Optional.empty()` when there are no non-null strings. Add a tie-breaker if the expected result among equal-length strings must be deterministic.

## C. Flattening, reduction, and numeric questions

### 18. Flatten a list of lists and remove duplicates

```java
List<Integer> distinctValues = nestedLists.stream()
        .filter(Objects::nonNull)
        .flatMap(Collection::stream)
        .filter(Objects::nonNull)
        .distinct()
        .collect(Collectors.toList());
```

Encounter order is preserved for an ordered source and sequential pipeline. If inner lists can be null, filter them before `flatMap`; if null values are meaningful, do not remove them.

### 19. Sum salaries without integer overflow

```java
long totalSalary = employees.stream()
        .mapToLong(Employee::getSalary)
        .sum();
```

Use a primitive stream to avoid boxing. The `long` type can still overflow for sufficiently large values; validate input ranges or use `BigInteger`/`BigDecimal` when the domain requires it.

### 20. Calculate average of a numeric list safely

```java
OptionalDouble average = numbers.stream()
        .mapToInt(Integer::intValue)
        .average();
```

An empty input produces an empty `OptionalDouble`. For financial amounts, use `BigDecimal` and an explicit `MathContext` or scale/rounding policy instead of `double`.

### 21. Find all pairs that sum to a target

A tempting stream solution uses nested streams:

```java
List<int[]> pairs = IntStream.range(0, numbers.size())
        .boxed()
        .flatMap(i -> IntStream.range(i + 1, numbers.size())
                .filter(j -> numbers.get(i) + numbers.get(j) == target)
                .mapToObj(j -> new int[] { numbers.get(i), numbers.get(j) }))
        .collect(Collectors.toList());
```

This is $O(n^2)$ and is only suitable for small lists. It also reports value pairs according to positions, so duplicate values can produce repeated pairs. For a large input, a loop with a hash-based lookup is usually clearer and can achieve expected $O(n)$ time; explain whether duplicate positions and pair ordering matter.

## D. Senior-level discussion and pitfalls

### 22. Why is `reduce` wrong for building a mutable list?

This is a poor pattern, especially in parallel:

```java
List<String> result = values.stream().reduce(
        new ArrayList<String>(),
        (list, value) -> { list.add(value); return list; },
        (left, right) -> { left.addAll(right); return left; });
```

`reduce` is intended for associative value combination and its identity must behave correctly across partitions. A mutable identity can be shared or combined unexpectedly. Use `collect`:

```java
List<String> result = values.stream()
        .collect(Collectors.toList());
```

### 23. When should you avoid parallel streams?

Avoid them by default for small inputs, blocking I/O, shared mutable side effects, order-sensitive work, or tasks requiring explicit per-request resource limits. Parallel streams commonly use the shared ForkJoin common pool, so blocking or long tasks can affect unrelated work. Benchmark representative data and include allocation, contention, and tail latency—not just a microbenchmark of one operation.

### 24. How do you keep a stream pipeline memory-bounded?

Avoid materializing every intermediate result when the source can be processed incrementally. Prefer short-circuiting operations such as `findFirst` or `limit` when their semantics fit, and avoid `sorted` or `distinct` on unbounded sources. For very large files, stream lines with `Files.lines(path)` inside try-with-resources and ensure the stream is closed:

```java
try (Stream<String> lines = Files.lines(path, StandardCharsets.UTF_8)) {
    long matchingLines = lines
            .filter(line -> line.contains("ERROR"))
            .count();
}
```

A stream API does not guarantee low memory use: stateful operations and collecting terminals can retain substantial data.

### 25. Is a Stream always better than a loop?

No. Streams are useful for clear transformations, grouping, and reductions. A loop can be easier to debug, faster for tight hot paths, safer when short-circuiting has complex control flow, or more memory-efficient for stateful one-pass algorithms. Choose the simplest correct implementation, then profile actual bottlenecks.

## E. More Java 8 Stream coding challenges

### 26. Find the third-highest distinct salary

```java
Optional<Long> thirdHighestSalary = employees.stream()
        .map(Employee::getSalary)
        .distinct()
        .sorted(Comparator.reverseOrder())
        .skip(2)
        .findFirst();
```

State whether ranking counts distinct salary values or employees. Sorting is simple and costs $O(n\log n)$; a bounded top-three structure is preferable when the input is large and only a few ranks are required.

### 27. Group employees by department and collect their names

```java
Map<String, List<String>> namesByDepartment = employees.stream()
        .collect(Collectors.groupingBy(
                Employee::getDepartment,
                Collectors.mapping(Employee::getName, Collectors.toList())));
```

`mapping` lets the downstream collector transform each employee without first building `Map<String, List<Employee>>`. Decide how null departments and names should be treated.

### 28. Build a nested department-to-age-band count map

```java
Map<String, Map<String, Long>> countsByDepartmentAndAgeBand = employees.stream()
        .collect(Collectors.groupingBy(
                Employee::getDepartment,
                Collectors.groupingBy(
                        employee -> employee.getAge() < 30 ? "under-30" : "30-plus",
                        Collectors.counting())));
```

Nested grouping is expressive but produces nested mutable maps. If the result is an API response, consider a DTO or a flatter key type rather than exposing collector implementation details.

### 29. Produce salary statistics per department

```java
Map<String, LongSummaryStatistics> salaryStatsByDepartment = employees.stream()
        .collect(Collectors.groupingBy(
                Employee::getDepartment,
                Collectors.summarizingLong(Employee::getSalary)));
```

Each `LongSummaryStatistics` provides count, sum, min, max, and average in one pass. Sum overflow is still possible for extreme values; define numeric limits for the domain.

### 30. Find the youngest employee in each department

```java
Map<String, Optional<Employee>> youngestByDepartment = employees.stream()
        .collect(Collectors.groupingBy(
                Employee::getDepartment,
                Collectors.minBy(Comparator.comparingInt(Employee::getAge))));
```

The result maps each observed department to an `Optional<Employee>`. Add a stable tie-breaker, such as employee ID, if deterministic choice among equal ages is required.

### 31. Sort names case-insensitively with a deterministic tie-breaker

```java
List<String> sortedNames = employees.stream()
        .map(Employee::getName)
        .filter(Objects::nonNull)
        .sorted(String.CASE_INSENSITIVE_ORDER.thenComparing(Comparator.naturalOrder()))
        .collect(Collectors.toList());
```

The second comparator makes names differing only by case deterministic. For human-language sorting, use a configured `Collator`; simple case-insensitive ordering is not locale-aware collation.

### 32. Count normalized words across multiple lines

```java
Map<String, Long> wordCounts = lines.stream()
        .filter(Objects::nonNull)
        .flatMap(line -> Arrays.stream(line.toLowerCase(Locale.ROOT).split("\\s+")))
        .filter(token -> !token.isEmpty())
        .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
```

This normalizes case and splits on whitespace but leaves punctuation attached. Clarify tokenization rules and input size; collecting all unique word counts requires memory proportional to unique tokens.

### 33. Find all values that occur more than once, with their counts

```java
Map<String, Long> duplicateCounts = values.stream()
        .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()))
        .entrySet()
        .stream()
        .filter(entry -> entry.getValue() > 1L)
        .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue));
```

If the output order matters, use an ordered grouping map and collect into a `LinkedHashMap`. Null input policy should be explicit.

### 34. Convert a list into a map of each key to all values

Given `List<Order> orders` and `Order::getCustomerId`:

```java
Map<Long, List<Order>> ordersByCustomer = orders.stream()
        .collect(Collectors.groupingBy(Order::getCustomerId));
```

Use `groupingBy` when duplicates are valid. `toMap` without a merge function is the wrong collector for one-to-many data because it throws on duplicate keys.

### 35. Remove nulls and blanks, then return sorted unique strings

```java
List<String> cleanValues = values.stream()
        .filter(Objects::nonNull)
        .map(String::trim)
        .filter(value -> !value.isEmpty())
        .distinct()
        .sorted()
        .collect(Collectors.toList());
```

This treats strings that differ only by leading or trailing whitespace as duplicates after trimming. If case normalization is required, apply a documented locale-safe policy before `distinct()`.

### 36. Preserve the first employee for each department

```java
Map<String, Employee> firstByDepartment = employees.stream()
        .collect(Collectors.toMap(
                Employee::getDepartment,
                Function.identity(),
                (first, later) -> first,
                LinkedHashMap::new));
```

The merge policy depends on encounter order, so this is appropriate only when the source has meaningful order. Parallel streams can make a first-value business rule less obvious; prefer explicit ordering or a sequential pipeline.

### 37. Compare two lists and return values only in the first

```java
Set<String> secondSet = new HashSet<String>(secondList);
List<String> onlyInFirst = firstList.stream()
        .filter(value -> !secondSet.contains(value))
        .collect(Collectors.toList());
```

This is membership difference and preserves duplicates and encounter order from the first list. If the question means mathematical set difference, call `distinct()` and define equality semantics. Constructing a set gives expected $O(n+m)$ time instead of repeatedly scanning both lists.

### 38. Verify that every employee has a valid name

```java
boolean allNamesValid = employees.stream()
        .allMatch(employee -> employee.getName() != null
                && !employee.getName().trim().isEmpty());
```

`allMatch` short-circuits on the first invalid value. It returns `true` for an empty stream (vacuous truth), which may or may not match the business rule; add a non-empty check if required.

### 39. Check whether any employee is in a target department

```java
boolean hasEngineering = employees.stream()
        .anyMatch(employee -> "Engineering".equals(employee.getDepartment()));
```

Calling `equals` on the constant avoids a null dereference if department is null. `anyMatch` stops once it finds a match and returns false for an empty stream.

### 40. Get the employee count, total salary, and average in one traversal

```java
LongSummaryStatistics salarySummary = employees.stream()
        .mapToLong(Employee::getSalary)
        .summaryStatistics();

long employeeCount = salarySummary.getCount();
long totalSalary = salarySummary.getSum();
double averageSalary = salarySummary.getAverage();
```

This calculates salary statistics in one traversal. It does not expose a separately rounded monetary average; use `BigDecimal` when currency precision matters.

### 41. Find each department's maximum salary without retaining employee lists

```java
Map<String, Long> maxSalaryByDepartment = employees.stream()
        .collect(Collectors.toMap(
                Employee::getDepartment,
                Employee::getSalary,
                Math::max));
```

The merge function handles multiple employees per department and retains only one `long` per key. It uses less intermediate memory than grouping full employee lists. Null department handling still needs a policy.

### 42. Group employees into salary bands

```java
Map<String, Long> employeesBySalaryBand = employees.stream()
        .collect(Collectors.groupingBy(
                employee -> employee.getSalary() < 50000 ? "below-50k"
                        : employee.getSalary() < 100000 ? "50k-to-99k" : "100k-plus",
                Collectors.counting()));
```

Use named methods or an enum when bands are reused or business-critical. Boundary definitions should be explicit, especially at exactly 50,000 and 100,000.

### 43. Keep one employee per ID, choosing the highest salary

```java
Map<Long, Employee> bestPaidById = employees.stream()
        .collect(Collectors.toMap(
                Employee::getId,
                Function.identity(),
                BinaryOperator.maxBy(Comparator.comparingLong(Employee::getSalary))));
```

This handles duplicate IDs with a defined merge rule. If duplicate IDs indicate corrupt input, silently merging is wrong; validate and report the data-quality error instead.

### 44. Find the longest word in each line

```java
List<Optional<String>> longestWordByLine = lines.stream()
        .map(line -> Arrays.stream(line.split("\\s+"))
                .filter(word -> !word.isEmpty())
                .max(Comparator.comparingInt(String::length)))
        .collect(Collectors.toList());
```

The outer list preserves line order; an empty or whitespace-only line maps to `Optional.empty()`. This counts punctuation as part of a word, so adjust tokenization if the interviewer defines words differently.

### 45. Process a large file without loading it all into memory

```java
try (Stream<String> lines = Files.lines(path, StandardCharsets.UTF_8)) {
    List<String> errors = lines
            .filter(line -> line.contains("ERROR"))
            .limit(100)
            .collect(Collectors.toList());
}
```

`Files.lines` is lazy and must be closed; try-with-resources does that. `limit(100)` bounds the collected result, but the operation may still scan many lines before finding 100 matches. For large production files, consider streaming each match directly to a bounded sink rather than retaining results.

### 46. Build a custom collector with `Collector.of`

Use a custom collector only when the built-in collectors do not express the required accumulation clearly. This example joins uppercase words with a separator:

```java
Collector<String, StringJoiner, String> upperCaseJoiner = Collector.of(
        () -> new StringJoiner(" | "),
        (joiner, word) -> joiner.add(word.toUpperCase(Locale.ROOT)),
        (left, right) -> left.merge(right),
        StringJoiner::toString);

String result = words.stream().collect(upperCaseJoiner);
```

The combiner must merge partial results consistently with the accumulator; this is essential if the collector is used with a parallel stream. Prefer `Collectors.joining` when the transformation and delimiter are all that is needed.

### 47. Find departments that have no employees

Given a master list of departments, `noneMatch` expresses the absence test directly:

```java
List<String> departmentsWithoutEmployees = allDepartments.stream()
        .filter(department -> employees.stream()
                .noneMatch(employee -> department.equals(employee.getDepartment())))
        .collect(Collectors.toList());
```

This makes up to $O(d \times e)$ comparisons for $d$ departments and $e$ employees. For larger inputs, first collect observed department names into a `Set`, then filter the master list with `!observedDepartments.contains(department)`. Decide how null department values should be treated.

### 48. Find distinct common values in two lists

Build a lookup set once, then filter the first list. This preserves the first list's encounter order while returning each common value once:

```java
Set<Integer> secondLookup = new HashSet<Integer>(secondList);
List<Integer> commonValues = firstList.stream()
        .filter(secondLookup::contains)
        .distinct()
        .collect(Collectors.toList());
```

The set makes membership checks expected $O(1)$, yielding expected $O(n + m)$ work overall. The `distinct()` call is important if the first list contains repeated values; remove it if occurrences, rather than distinct values, are required. Define null and equality policies for the element type.

## Interview practice checklist

Before writing a stream pipeline, clarify:

- Are null elements, null keys, duplicates, or empty input possible?
- Is encounter order significant? How are ties handled?
- Should matching values be distinct or distinct by object identity/key?
- What are the expected input size and memory limits?
- Is the operation CPU-bound, I/O-bound, or backed by a database that can do the aggregation?
- Is parallel execution allowed, and are all lambdas stateless and non-interfering?
- What numeric precision and overflow behavior are required?
- Can a loop or a bounded data structure solve the senior-level scale requirement better?

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
