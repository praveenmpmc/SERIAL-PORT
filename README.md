
# Serial Transfer of Single Byte / Character using 8051 (Keil)

## AIM
To write and execute an Embedded C Program for Serial Transfer of Single Byte / Character using 8051 in Keil.

## APPARATUS REQUIRED
- Personal Computer  
- Keil µVision Software  

## PROGRAM

### (i) Serial Port Transfer a Single Character

```
ORG 00H
MOV TMOD, #20H
MOV TH1, #0FCH
MOV SCON, #40H
SETB TR1
AG: MOV SBUF, #'B'
WAIT:JNB TI, WAIT
CLR TI 
SJMP AG
END

#include<reg51.h>
void main(void)
{
TMOD=0X20; //TIMER 1, MODE 2
TH1=0XFC;
SCON=0X40;
TR1=1;
while(1)
{
SBUF='B';
while(TI==0); T1=0;
}
}
```
### (ii) Serial Port to Transfer a Message

```
ORG 00H
MOV TMOD,#20H
MOV TH1,#0FCH
MOV SCON,#40H
SETB TR1
MOV B,30H
MOV DPTR,#4500H
AGAIN:MOVX A,@DPTR
MOV SBUF,A
WAIT:JNB TI,WAIT
CLR TI
INC DPTR
DJNZ B,AGAIN
END

#include<reg51.h>
#include<string.h>
void main(void)
{
unsigned char msg[]="Tamilselvan R";
unsigned char i;
int l = strlen(msg);
TMOD=0X20;//TIMER 1,MODE 2
TH1=0XFC;
SCON=0X40;
TR1=1;
for (i=0; i<l;i++)
{
SBUF= msg[i];
while(TI==0);
TI=0;
}
while(1);
}
```

### OUTPUT:
<img width="1569" height="699" alt="Screenshot 2025-11-09 151910" src="https://github.com/user-attachments/assets/62ff8c4c-5bb1-4311-8811-501eb6c45fec" />
<img width="1568" height="793" alt="Screenshot 2025-11-09 151925" src="https://github.com/user-attachments/assets/71ac68a4-7112-4f8d-977b-694a76ea1290" />

### RESULT:
Thus the Serial transfer of Single Byte / Character using 8051 KEIL was done and shown the output.
