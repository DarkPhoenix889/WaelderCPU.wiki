# Code snippets
This page is used to explain the vhdl code. The snippets do **not** have a specified order. The entire code will be added as soon as it'll be finished.
<br>
### Declaring the bus
The signal bus is neccessary for almost every operation of the CPU. It is declared as a signal in vhdl because it doesn't need to save values and is only used internally.  
Furthermore, the bus can only be written with one value at once - it is not possible that for example the ALU output and the pc-value are on the bus simultaneously. To achieve that, the cpu needs to have flags if and what value is currently on the bus.  <br>  
```vhdl
signal bus : std_logic_vector (7 downto 0);
    bus <= pc when ctrl_pc_out = '1' else
        ir when ctrl_ir_out = '1' else
        a_reg when ctrl_ar_out = '1' else
        b_reg when ctrl_br_out = '1' else
        c_reg when ctrl_cr_out = '1' else
        d_reg when ctrl_dr_out = '1' else
        e_reg when ctrl_er_out = '1' else
        h_reg when ctrl_hr_out = '1' else
        l_reg when ctrl_lr_out = '1' else
        m_reg when ctrl_mr_out = '1' else
        alu when ctrl_alu_out = '1' else
        mem(mar) when ctrl_ram_out = '1' else
        (others => '0');
```
---

### Decoding the Instruction

```vhdl
x  <= IR(7 downto 6);
y  <= IR(5 downto 3);
z  <= IR(2 downto 0);
```

