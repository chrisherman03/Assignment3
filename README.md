Assignment 3
Chris Herman

What I built:
- CPU4bit top integrating:
  - PC4 (4-bit) → InstructionMemory (16×4) -> IR_HI, IR_LO
  - RegisterFile (R0–R3), two reads + one write
  - ALU4 with control {S1,S0,Cin} (ADD 000, SUB 011, ADDC 001, PASS 100)
  - Writeback MUX (0=ALU, 1=IMM {0, IR_LO2, IR_LO1, IR_LO0})
  - ControlUnit: 5-state one-hot FSM (S0 IF1, S1 IF2, S2 DECODE, S3 EXECUTE, S4 WRITEBACK)
    - PC_inc = S0|S1, IR_HI_LD = S0, IR_LO_LD = S1
    - WB_sel = (IR_HI[3:2]==10), RF_WE = (isR|isI) & S4
- Top wiring: IR_HI[1:0]->RF dd (read1 & write), IR_LO[3:2]->RF ss (read2), RF->ALU->MUX->RF

Controls:
- CLK (tick to advance)
- RST (one tick to force S0=IF1)

Tests:
1) Program InstructionMemory (nibbles @ addresses 0–7)
   0: 9  (LDI R1,#5 HI)
   1: 5  (LDI R1,#5 LO)
   2: A  (LDI R2,#3 HI)
   3: 3  (LDI R2,#3 LO)
   4: 2  (ADD R2,R1 HI)
   5: 4  (ADD R2,R1 LO)
   6: 2  (SUB R2,R1 HI)
   7: 5  (SUB R2,R1 LO)

2) Reset & run
   - Set RST=1, tick CLK once (state=S0), set RST=0.
   - Keep ticking CLK; PC increments in IF1/IF2, IR_HI/IR_LO load on S0/S1.

3) Checkpoints (screenshots/waveforms)
   - During ADD EXECUTE (S3): ALU_D = 0x8
   - During SUB EXECUTE (S3): ALU_D = 0x3
   - After WRITEBACK (S4): R1 = 0x5, R2 = 0x3

Notes:
- R-type decode (IR_HI[3:2]=00): funct = IR_LO[1:0] -> ADD(00), SUB(01), ADDC(10), PASS(11)
- LDI (IR_HI[3:2]=10, IR_LO[3]=0): Writeback selects IMM (0xxx -> 0 & IR_LO[2:0])
