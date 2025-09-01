# Arithmetic-operation-using-8086
# 8086 Assembly Language Programs for Arithmetic Operations

## AIM

To write and execute Assembly Language Programs to perform arithmetic operations for the 8086 microprocessor.

---

## APPARATUS REQUIRED

* Personal Computer with MASM Software

---

## 1. ADDITION

#### Algorithm

1. Initialize memory location in HL register.
2. Store 1st data.
3. Increment HL to enter 2nd data.
4. Move 2nd number to accumulator.
5. Decrement HL.
6. Add value in memory with accumulator.
7. Store result.
8. Stop.


## FLOW CHART
<img width="707" height="1024" alt="image" src="https://github.com/user-attachments/assets/b5a7062d-e294-47cd-9683-a40de25e82de" />


#### Program

```asm
CODE SEGMENT
ASSUME CS: CODE, DS: CODE
ORG 1000H
MOV SI,2000H
MOV CL,00H
MOV AX,[SI]
MOV BX,[SI+02H]
ADD AX,BX
JNC L1
INC CL
L1:
MOV [SI+04H],AX
MOV [SI+06H],CL
MOV AH,4CH
INT 21H
CODE ENDS
END
```

#### Output Table

| MEMORY LOCATION (INPUT) | MEMORY LOCATION (OUTPUT) |
|------------------------ | ------------------------ |
|  1200: 12               |  1204: 24                |
|  1201: 34               |  1205: 68                |
|  1202: 12               |  1205: 00                |
|  1203: 34               |  1207: c4                |
#### Manual Calculations

![WhatsApp Image 2025-09-01 at 21 58 40_62484a5c](https://github.com/user-attachments/assets/fd4e907a-47d6-4c3e-9d44-5a6d889428ad)


## OUTPUT IMAGE FROM MASM SOFTWARE
<img width="635" height="437" alt="Screenshot 2025-09-01 213803" src="https://github.com/user-attachments/assets/80f81987-6eee-4136-86e4-ac8a6c266ef4" />


## 2. SUBTRACTION

#### Algorithm

1. Initialize memory and store 1st data.
2. Increment to get 2nd data.
3. Move 2nd data to accumulator.
4. Subtract memory content.
5. Store result.

## FLOWCHART

<img width="578" height="797" alt="image" src="https://github.com/user-attachments/assets/564c3c7a-33ce-4a1c-8920-beb5c24b9b47" />


#### Program
```asm
CODE SEGMENT
ASSUME CS: CODE, DS: CODE
ORG 1000H
MOV SI,1200H
MOV CL,00H
MOV AX,[SI]
MOV BX,[SI+02H]
SUB AX,BX
JNC L1
INC CL
L1:
MOV [SI+04H],AX
MOV [SI+06H],CL
MOV AH,4CH
INT 21H
CODE ENDS
END
```


#### Output Table

| MEMORY LOCATION (INPUT) | MEMORY LOCATION (OUTPUT) |
| ----------------------- | ------------------------ |
|  1200: 12               | 1204: 00                 |
|  1201: 34               | 1205: 00                 |
|  1202: 12               | 1206: 00                 |
|  1203: 34               | 1207: c4                 |
#### Manual Calculations
![WhatsApp Image 2025-09-01 at 22 10 53_13296ff8](https://github.com/user-attachments/assets/3cba2fd7-ab04-411a-9707-f61f059d4738)



## OUTPUT SCREEN FROM MASM SOFTWARE
<img width="637" height="403" alt="image" src="https://github.com/user-attachments/assets/e75b6e1d-9058-413e-ae72-69f5a75dc0af" />


## 3. MULTIPLICATION

#### Algorithm

1. Initialize memory and store operands.
2. Move operands to registers.
3. Multiply.
4. Store result.

##FLOWCHART

<img width="569" height="906" alt="image" src="https://github.com/user-attachments/assets/88be88ff-2896-4a88-b73d-84ccffd2fcf9" />



#### Program

```asm
CODE SEGMENT
ASSUME CS: CODE, DS: CODE
ORG 1000H
MOV SI,2000H
MOV DX,0000H
MOV AX,[SI]
MOV BX,[SI+02H]
MUL BX
MOV [SI+04H],AX
MOV [SI+06H],DX
MOV AH,4CH
INT 21H
CODE ENDS
END
```

#### Output Table

| MEMORY LOCATION (INPUT) | MEMORY LOCATION (OUTPUT) |
| ----------------------- | ------------------------ |
|   1200: 12              |  1204: 44                |
|   1201: 34              |  1205: 51                |
|   1202: 12              |  1206: 97                |
|   1203: 34              |  1207: 0A                |
#### Manual Calculations

![WhatsApp Image 2025-09-01 at 22 32 31_1a9349d7](https://github.com/user-attachments/assets/63187f81-64e3-4267-a9e2-87112c6f2f30)


## OUTPUT SCREEN FROM MASM SOFTWARE
<img width="641" height="391" alt="image" src="https://github.com/user-attachments/assets/b299b0b5-1160-486c-b4b7-781e5128f7e7" />


## 4. DIVISION

#### Algorithm

1. Load memory location of operands.
2. Perform division.
3. Store result.

   ## FLOWCHART
<img width="1065" height="802" alt="image" src="https://github.com/user-attachments/assets/25b4a483-0d42-494b-8639-1af3ea17191b" />


#### Program

```asm
CODE SEGMENT
ASSUME CS: CODE, DS: CODE
ORG 1000H
MOV SI,2000H
MOV DX,0000H
MOV AX,[SI]
MOV BX,[SI+02H]
DIV BX
MOV [SI+04H],AX
MOV [SI+06H],DX
MOV AH,4CH
INT 21H
CODE ENDS
END
```

#### Output Table

| MEMORY LOCATION (INPUT) | MEMORY LOCATION (OUTPUT) |
| ----------------------- | ------------------------ |
|   1200: 12              |  1204: 01                |
|   1201: 34              |  1205: 00                |
|   1202: 12              |  1206: 00                |
|   1203: 34              |  1207: 00                |

#### Manual Calculations
![WhatsApp Image 2025-09-01 at 22 44 36_012ec3c2](https://github.com/user-attachments/assets/6072dabd-bd55-48a5-bd99-2f47c46dca6b)


## OUTPUT FROM MASM SOFTWARE
<img width="637" height="394" alt="image" src="https://github.com/user-attachments/assets/67ec545d-a654-49fe-b909-5973f781197a" />



## RESULT

Thus, the Assembly Language Programs for 8086 to perform arithmetic operations (Addition, Subtraction, Multiplication, and Division) using both direct and indirect methods were successfully written and executed using MASM.
