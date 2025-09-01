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
| ----------------------- | ------------------------ |
|![addition](https://github.com/user-attachments/assets/66f9d69b-377b-449a-84cd-b56fa692e50c) | ![addition output](https://github.com/user-attachments/assets/b3ca20cc-19d0-46e9-ad61-82a9646940ef) |

|![calculation](https://github.com/user-attachments/assets/06a345b8-03b4-4303-b693-806644280db6)|


(Add your calculation here)

---

## OUTPUT IMAGE FROM MASM SOFTWARE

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



#### Output Table

| MEMORY LOCATION (INPUT) | MEMORY LOCATION (OUTPUT) |
| ----------------------- | ------------------------ |
|      ![WhatsApp Image 2025-09-01 at 21 08 50_556c6e9f](https://github.com/user-attachments/assets/2bb9a944-fe47-4be3-b02a-f839c0529179)| ![WhatsApp Image 2025-09-01 at 21 11 05_c055022a](https://github.com/user-attachments/assets/f5f6195e-5986-481e-be20-007f67865967)|

#### Manual Calculations

|![WhatsApp Image 2025-09-01 at 21 29 05_4548f758](https://github.com/user-attachments/assets/f287255d-b5f4-43f4-9235-3feebe741a65)|


---


## OUTPUT SCREEN FROM MASM SOFTWARE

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
|      ![WhatsApp Image 2025-09-01 at 21 19 30_2db2a47b](https://github.com/user-attachments/assets/12686ed5-0fed-41e4-9a6d-b51532e186fb)|    ![WhatsApp Image 2025-09-01 at 21 20 29_cbdbd8dd](https://github.com/user-attachments/assets/134316c6-88e5-4e28-99c5-f10ddf806d07) |



#### Manual Calculations
|![WhatsApp Image 2025-09-01 at 21 29 06_59978c31](https://github.com/user-attachments/assets/bf09e484-b5ca-4608-b7ab-4c5e0c4638ea)|

---

## OUTPUT SCREEN FROM MASM SOFTWARE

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
|              ![WhatsApp Image 2025-09-01 at 21 12 46_6db0f803](https://github.com/user-attachments/assets/01715ca6-d16b-4c08-935c-bae7b604d31e) |       ![WhatsApp Image 2025-09-01 at 21 17 56_6b0b25da](https://github.com/user-attachments/assets/efce1582-ba64-4d36-975e-a2a05add82c1) |

#### Manual Calculations

|![WhatsApp Image 2025-09-01 at 21 29 06_82d8d7d7](https://github.com/user-attachments/assets/54d50a74-5693-4526-aaaf-1bcccbfffb44)|


---
## OUTPUT FROM MASM SOFTWARE



## RESULT

Thus, the Assembly Language Programs for 8086 to perform arithmetic operations (Addition, Subtraction, Multiplication, and Division) using both direct and indirect methods were successfully written and executed using MASM.
