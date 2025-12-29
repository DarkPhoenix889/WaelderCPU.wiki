# Code snippets
This page is used to explain the vhdl code. The snippets do **not** have a specified order. The entire code will be added as soon as it'll be finished.  
Jump to the *sections*:  
[Flags](#flags)  
[Bus](#bus)  
[Decoding the Instruction](#decoding-the-instruction)   
<br>

## Flags 
### Output Flags - R
Output flags will be set when registers need to send data to the bus. They are required to prevent multiple access of the bus simultaniously.
```vhdl
-- flag declaration --
    ------------------output control flags-------------------------------|
    signal ctrl_pc_out : in std_logic;      --program counter out
    signal ctrl_ir_out : in std_logic;      --instruction register out
    signal ctrl_alu_out : in std_logic;     --arithmetic logical unit out
    signal ctrl_ram_out : in std_logic;     --random access memory out
    signal ctrl_ar_out : in std_logic;      --register a out
    signal ctrl_br_out : in std_logic;      --reg b out
    signal ctrl_cr_out : in std_logic;      --reg c out
    signal ctrl_dr_out : in std_logic;      --reg d out
    signal ctrl_er_out : in std_logic;      --reg e out
    signal ctrl_lr_out : in std_logic;      --reg l out
    signal ctrl_hr_out : in std_logic;      --reg h out
    signal ctrl_mr_out : in std_logic;      --reg m out (16bit)
```  

### Input Flags - R
Input Flags are required in order to be able to write registers. They can also be useful for information what and if a register currently is being written or not.
```vhdl
-- flag declaration --
    -------------------input control flags-------------------------------|
    signal ctrl _ram_in : in std_logic;     --ram in
```  
<br>

## Bus - R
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
<br>

## Decoding the Instruction - K

```vhdl
-- Opcode-Felder
signal ir      : std_logic_vector(7 downto 0);
signal x       : std_logic_vector(1 downto 0);
signal y       : std_logic_vector(2 downto 0);
signal z       : std_logic_vector(2 downto 0);

type instr_t is (
NOP, RST, INR, DCR, CAL, RET, CCC, RCC, JMP, JCC, PUSH, LOAD, ALU, RLC, RRC, LDR, INP, OUT, MOV);
signal instr : instr_t;

x <= ir(7 downto 6);  -- Typ
y <= ir(5 downto 3);  -- DDD / SSS / CCC / ALU-OP
z <= ir(2 downto 0);  -- Sekundärtyp

case x is

 when "00" =>
       case z is
        when "000" =>
	
	if y = "000" then
	instr <= > NOP; end case;
	elseif y = "001" then
		if z = "000"
                instr <= INP; end case;
		else if z = "001"
		instr <= OUT; end case;
	
        when "001" => instr <= RST;  end case;
        when "010" => instr <= JMP;  end case;
        when "100" => instr <= CAL;  end case;
        when "101" => instr <= RET;  end case;
      end case;
 end case;

 when "01" =>
 	case z is
	 when "000" => instr <= INR; end case;
	 when "001" => instr <= DCR; end case;
	 when "101" => instr <= PUSH; end case;
	 when "110" => instr <= LOAD; end case;
	 when "010" => instr <= RLC; end case;
	 when "011" => instr <= RRC; end case;
 	 when "100" => instr <= LDR; end case;
	end case;
 end case;

 when "10" =>
  instr <= MOV; 
 end case;
 
 end case;

 when "11" =>
 	case z is
	 when "100" => instr <= CCC; end case;
 	 when "101" => instr <= RCC; end case;
 	 when "110" => instr <= JCC; end case;
 	 when "00X" => instr <= ALU; end case;
	end case;
end case;


```

## ALU CTRL - K & R
```vhdl

--alu control register
    signal ctrl_alu : std_logic_vector (2 downto 0);

--alu decode instruction

 case ctrl_alu is:
  
  when "000" =>
   -- ADD
  end case;

  when "001" =>
   -- SUB
  end case;

  when "010" =>
   -- AND
  end case;

  when "011" =>
   -- OR
  end case;

  when "100" =>
   -- NOT
  end case;

  when "101" =>
   -- XOR
  end case;

  when "110" =>
   -- COMP
  end case;

  when "111" =>
   -- Undefined
  end case;


```



