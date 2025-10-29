<h1>MPMC SKILL ASSESSMENT 1</h1>
<h1>write an assembly language program in 8051 to generate the Fibonacci series up to N terms and store the sequence in memory.</h1>


<h1>Aim</h1>

 To write an assembly language program to generate the Fibonacci series up to N terms using the 8051 microcontroller and store the sequence in memory.
<h1>APPARATUS REQUIRED</h1> 
 8051 Microcontroller (AT89C51 or compatible)
  Keil µVision IDE (for assembly program development)
  Proteus Software (for simulation)
  Required connecting wires and power supply
<H1>ALGORITHM</H1>

 1.Start the program.

2.Initialize registers:

  R0 → memory pointer (starting address to store results)

R1 → first number (0)

R2 → second number (1)

R3 → counter (N terms)

3.Store the first two Fibonacci numbers in memory.

4.Decrement counter by 2 since two terms are already stored.

5.Loop to:

Add previous two numbers.

Store the result in memory.

Update registers for next iteration.

Decrement counter until zero.

6.Stop the program.


PROGRAM
```ASM
ORG 0000H
MOV R0, #0x40
MOV A, #0
MOV @R0, A
INC R0
MOV A, #1
MOV @R0, A
MOV A, 0x30
CJNE A, #2,SKIP
SJMP DONE
SKIP:
MOV R2, A
DEC R2
DEC R2
MOV R1, #0x40
NEXT:
MOV A, @R1
INC R1
ADD A, @R1
INC R0
MOV @R0, A
DJNZ R2, NEXT
DONE:
SJMP DONE
END
```
<h1>OUTPUT</h1>
<img width="1649" height="725" alt="Screenshot 2025-10-28 151831" src="https://github.com/user-attachments/assets/071f9f82-a6e6-426b-9cf5-015d65ee0a74" />

<h1>RESULT</h1>
Thus an assembly language program in 8051 to generate the Fibonacci series up to N terms and store the sequence in memory using keil was done and shown the output.
