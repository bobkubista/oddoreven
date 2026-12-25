<H1>Even or Odd </H1>

Given an array of numbers, determine whether the sum of all of the numbers is odd or even.

Give your answer in string format as ‘odd’ or ‘even’. If the input array is empty consider it as: [0] (array with a zero).

Example:

oddOrEven([0]) returns “even”
oddOrEven([2, 5, 34, 6]) returns “odd”
oddOrEven([0, -1, -5]) returns “even”

## Build

Requires Java 25 and Maven 3.9 or newer.

- `mvn verify` runs the tests, JaCoCo coverage and the Spotless format check.
- `mvn spotless:apply` fixes the formatting when the check fails.

Jenkins on the kvm-server cluster builds every branch with the shared library step `kataPipeline` (jenkins-shared-library ADR-0004); builds of `master` are also analysed in SonarQube (Community Edition keeps one analysis per project, so feature branches are not sent).
