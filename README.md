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

## FLOWCHART (ASCENDING ORDER)
<img width="1199" height="1312" alt="image" src="https://github.com/user-attachments/assets/732c00d5-8130-471a-ba6c-b0b79ff404f8" />


## Program (Ascending order)

```asm
ORG 0000H

        MOV R4,#04H

AGAIN:  MOV R3,#04H
        MOV R0,#30H

LOOP1:  MOV A,@R0
        MOV B,A
        INC R0
        MOV A,@R0
        CJNE A,B,CONTINUE

CONTINUE:
        JNC SKIP
        MOV @R0,B
        DEC R0
        MOV @R0,A
        INC R0

SKIP:   DJNZ R3,LOOP1
        DJNZ R4,AGAIN

STOP:   SJMP STOP

END



```


## OUTPUT(Ascending order)

<img width="1904" height="1068" alt="Screenshot 2026-10-24 143731" src="https://github.com/user-attachments/assets/94863283-6c6b-4031-b79b-e083587aa038" />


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

## FLOWCHART (Descending order)
<img width="1199" height="1312" alt="image" src="https://github.com/user-attachments/assets/a64623e1-a656-410a-a526-8161c406a30f" />


## Program (Descending order)

```asm
ORG 0000H

        MOV R4,#04H

AGAIN:  MOV R3,#04H
        MOV R0,#30H

LOOP1:  MOV A,@R0
        MOV B,A
        INC R0
        MOV A,@R0
        CJNE A,B,CONTINUE

CONTINUE:
        JC SKIP
        MOV @R0,B
        DEC R0
        MOV @R0,A
        INC R0

SKIP:   DJNZ R3,LOOP1
        DJNZ R4,AGAIN

STOP:   SJMP STOP

END



```



## OUTPUT(Descending order)

<img width="1535" height="862" alt="Screenshot 2026-10-24 143001" src="https://github.com/user-attachments/assets/e7b1b8b6-195b-4da1-9ab4-18584b0a994d" />


---
## RESULT:
Thus the sorting of given data was done using 8051 keil software.

