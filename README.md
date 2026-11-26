# Sorting-of-a-number-using-8051

## Aim
To write and execute an Assembly Language Program for sorting data in Ascending and  descending order using 8051 microcontroller on Keil software.
---

## Apparatus Required
- Personal Computer  
- Keil µVision software  
---

## Algorithm(ASCENDING ORDER)

1. Start the program.
2. Initialize the outer loop counter R4 with 04H.
3. Initialize the inner loop counter R3 with 04H.
4. Initialize R0 with 30H to point to the first memory location.
5. Load the first element into accumulator A.
6. Copy the contents of A into register B.
7. Increment R0 to point to the next memory location.
8. Load the second element into accumulator A.
9. Compare the contents of A and B.
10. If A is equal to B, skip the swapping operation.
11. If A is greater than B, skip the swapping operation.
12. If A is less than B, swap the two elements by storing the smaller element in the previous memory location and the larger element in the current memory location.
13. Decrement the inner loop counter R3.
14. If R3 is not zero, repeat from Step 5.
15. Decrement the outer loop counter R4.
16. If R4 is not zero, repeat from Step 3.
17. The sorted elements are stored in ascending order in memory locations 30H to 34H.
18. Stop the program.
---

## Program (Ascending order)

```asm




```
## OUTPUT(Ascending order)



---

## Algorithm(Descending order)
1. Start the program.
2. Initialize the outer loop counter R4 with 04H.
3. Initialize the inner loop counter R3 with 04H.
4. Initialize R0 with 30H to point to the first memory location.
5. Load the first element into accumulator A.
6. Copy the contents of A into register B.
7. Increment R0 to point to the next element.
8. Load the second element into accumulator A.
9. Compare the contents of A and B.
10. If A is less than B, skip the swapping operation.
11. Otherwise, swap the two elements by storing the larger element in the previous memory location and the smaller element in the current memory location.
12. Decrement the inner loop counter R3.
13. If R3 is not zero, repeat from Step 5.
14. Decrement the outer loop counter R4.
15. If R4 is not zero, repeat from Step 3.
16. The sorted elements are stored in descending order in memory locations 30H to 34H.
17. Stop the program.
---
## Program (Descending order)

```asm




```
## OUTPUT(Descending order)



---
## RESULT:
Thus the sorting of given data was done using 8051 keil software.

