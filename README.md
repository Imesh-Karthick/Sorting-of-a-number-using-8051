# Sorting-of-a-number-using-8051

## Aim
To write and execute an Assembly Language Program for sorting data in Ascending and  descending order using 8051 microcontroller on Keil software.
---

## Apparatus Required
- Personal Computer  
- Keil µVision software  
---

## Algorithm(ASCENDING ORDER)

1.Start the program.

2.Initialize the Data Pointer (DPTR) with external memory address 4500H.

3.Read the 8-bit number from external memory location 4500H into accumulator A.

4.Copy the number from accumulator A into register R0.

5.Initialize the 16-bit factorial result as 0001H:
    - Store 01H in internal memory location 30H (lower byte).
    - Store 00H in internal memory location 31H (higher byte).

6.Load the lower byte of the result from memory location 30H into accumulator A.

7.Copy the contents of register R0 into register B.

8.Execute MUL AB to multiply the lower byte by R0.

9.Store the multiplication result:
    - Lower byte (A) in memory location 32H.
    - Higher byte (B) in memory location 33H.

10.Load the higher byte of the factorial result from memory location 31H into accumulator A.

11.Copy R0 into register B and execute MUL AB.

12.Add the contents of memory location 33H to accumulator A using ADD A, 33H.

13.Store the updated higher byte in memory location 31H.

14.Copy the lower byte from memory location 32H into memory location 30H.

15.Decrement R0 using DJNZ R0, LOOP. If R0 is not zero, repeat Steps 6–14.

16.Initialize DPTR with external memory address 4501H.

17.Transfer the lower byte of the factorial result from memory location 30H into accumulator A and store it at external memory location 4501H.

18.Increment DPTR to point to external memory location 4502H.

19.Transfer the higher byte of the factorial result from memory location 31H into accumulator A and store it at external memory location 4502H.

20.Execute SJMP HERE to stop further execution using an infinite loop.

21.End

---

## Program (Ascending order)

```asm




```
## OUTPUT(Ascending order)



---

## Algorithm(Descending order)
1. Initialize the register **R7** with count.  
2. Get first two elements in two registers.  
3. Compare the two elements of data:  
   - If the value of **R0** register is high, then exchange **A** and **R0** data.  
   - Else, increment pointer and decrement register **R7**.  
4. Check if **R7 = 0**, then move the contents of **R0** and **A**.  
5. Again increment pointer and decrement **R7**.  
6. Check if **R7 = 0**:  
   - If **No**, repeat the process from Step 2.  
   - If **Yes**, stop the program.  
---
## Program (Descending order)

```asm




```
## OUTPUT(Descending order)



---
## RESULT:
Thus the sorting of given data was done using 8051 keil software.

