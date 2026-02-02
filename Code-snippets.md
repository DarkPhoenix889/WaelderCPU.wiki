# Code snippets
This page is used to explain the vhdl code. The snippets do **not** have a specified order. The entire code will be added as soon as it'll be finished.  
Jump to the *sections*:  
[Common mistakes](#common-mistakes)  
[Flags](#flags)  
[Bus](#bus)  
[Decoding the Instruction](#decoding-the-instruction)   
[Asynchronous Reset](#async-reset)  
<br>

## Common Mistakes  
_**"The only real mistake is the one from which we learn nothing"**_ -Eleanor Roosevelt  
Mistakes are constantly being made by everyone even if we try our best not to do them - here we will be listing our most common mistakes so you _(hopefully)_ will be able to do it correctly without making those mistakes!
<br>

### F*cking up Architecture - R  
#### Assigning signals at the wrong place
One of the most supid mistakes at the beginning was that we were rusty in vhdl and were not only declaring signals in the architecture **before** the begin but also writing processes and assigning signals, variables, etc.  
This led to a code that was entirely underlined in red and wasn't capable of running a proper linter or synthesis.  
#### Not using any process  
Another big mistake was that we weren't sure how and when to use processes so we dodged them completely and you can figure out by yourself how that went down...  
Anyways after a lot of rereading old code and documentations about vhdl we figured out when to use processes and how we work with them and implement them.  
#### Wrong process sensitive list  
Alright this shouldn't be this big of a problem but sadly it was. The sensitive list of a process describes when a process is being called - for example if there is a signal called _ctrl_alu_out_ in the sensitive list, then the process will be called after any change of that signal _ctrl_alu_out_ but we thought it works more like a parameter list of methods such as in C#.  
<br>  

### Using Code from another version of your coding language - R
We are using VHDL 2002 in general in our school because there has never been the need for version 2008 or even 2019. However it turns out if you are coding a lot in VHDL and research on the internet without being careful enough you end up writing VHDL 2008 code in your version 2002 projects and run into a lot of problems that you couldn't even imagine would be so time consuming to fix.  
For example for our bus we wanted to safe space and write cleaner code instead of using a very long if-elsif nesting. So I went on the big world wide web and found Concurrent and conditional signal assignment and instantly implemented it in the code. Vivado was throwing syntax errors which I couldn't figure out how to solve them.  
Then only after discovering the error message "this construct is only supported in VHDL 1076-2008" I figured out that there are different VHDL versions. After another dive in the internet and discovering that conditional assignments of signals are only after version 2008 I changed the code and now it works perfectly fine. So remember to always read every detail on documentations.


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
Furthermore, the bus can only be written with one value at once - it is not possible that for example the ALU output and the pc-value are on the bus simultaneously. To achieve that, the cpu needs to have flags if and what value is currently on the bus.  
Current code for the bus<br>  
```vhdl
 --------------------------bus declaration----------------------------|
    signal data_bus : std_logic_vector (7 downto 0);

begin

 ------------------------------data bus-------------------------------|
    process (ctrl_pc_out, ctrl_ir_out, ctrl_ar_out, ctrl_br_out, ctrl_cr_out, ctrl_dr_out, ctrl_er_out, 
             ctrl_lr_out, ctrl_hr_out, ctrl_alu_out)
    begin
    
        if ctrl_pc_out = '1' then
            data_bus <= pc;
        elsif ctrl_ir_out = '1' then
            data_bus <= ir;
        elsif ctrl_ar_out = '1' then
            data_bus <= a_reg;
        elsif ctrl_br_out = '1' then
            data_bus <= b_reg;
        elsif ctrl_cr_out = '1' then
            data_bus <= c_reg;
        elsif ctrl_dr_out = '1' then
            data_bus <= d_reg;
        elsif ctrl_er_out = '1' then
            data_bus <= e_reg;
        elsif ctrl_hr_out = '1' then
            data_bus <= h_reg;
        elsif ctrl_lr_out = '1' then
            data_bus <= l_reg;
        elsif ctrl_alu_out = '1' then
            data_bus <= alu_result;
        else
        --mem(mar) when ctrl_ram_out = '1' else memory is implemented later on
        data_bus <= (others => '0');
        end if;
    end process;    
```
<br>

First prototype of bus - many mistakes such as:
* conditional signal assignments only work after VHDL 2008
* You cannot assign signals before the **begin** part of the architecture because that is the part where only signals are declared and not assigned
* not using a process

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

## Decoding the Instruction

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

## CU
```vhdl
-- Das Memory Address Register (MAR) speichert die Speicheradresse für den aktuellen Speicherzugriff und entkoppelt Adress- von Datenbus.
signal mar : std_logic_vector(15 downto 0);
process(clk)
begin
    if rising_edge(clk) then
        if ctrl_mar_in = '1' then
            mar <= bus;
        end if;
    end if;
end process;

```


## ALU CTRL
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
<br>  

## async reset

In order to have an emergency plug if nothing works anymore - there is the async reset. It also functions as a way to start everything from zero.  
Firstly there was an entire way to long reset process which obviously didn't work because every signal was multiple driven because of that.
```vhdl  
  -- -----------------------------async reset-----------------------------|
    --NOTE: needs to be implemented when using the signals in order to avoid multiple driven signals 
    ------------------------------------------------------------------------|
    PROCESS (reset)
    BEGIN
        IF reset = '1' THEN
            --output control flags--|
            ctrl_pc_l_out <= '0';
            ctrl_pc_h_out <= '0';
            ctrl_ir_out <= '0';
            ctrl_alu_out <= '0';
            ctrl_ram_out <= '0';
            ctrl_ar_out <= '0';
            ctrl_br_out <= '0';
            ctrl_cr_out <= '0';
            ctrl_dr_out <= '0';
            ctrl_er_out <= '0';
            ctrl_lr_out <= '0';
            ctrl_hr_out <= '0';
            ctrl_mr_out <= '0';

            --input control flags--|
            ctrl_pc_l_in <= '0';
            ctrl_pc_h_in <= '0';
            ctrl_ir_in <= '0';
            ctrl_mar_h_in <= '0';
            ctrl_mar_l_in <= '0';
            ctrl_ar_in <= '0';
            ctrl_br_in <= '0';
            ctrl_cr_in <= '0';
            ctrl_dr_in <= '0';
            ctrl_er_in <= '0';
            ctrl_lr_in <= '0';
            ctrl_hr_in <= '0';
            -- ctrl_mr_in <= '0'; register m is just wiring of h and l and cannot be directly written to
            ctrl_ram_in <= '0';

            --instruction register--|
            i_reg <= (OTHERS => '0');

            --general purpose register--|
            a_reg <= (OTHERS => '0');
            b_reg <= (OTHERS => '0');
            c_reg <= (OTHERS => '0');
            d_reg <= (OTHERS => '0');
            e_reg <= (OTHERS => '0');
            l_reg <= (OTHERS => '0');
            h_reg <= (OTHERS => '0');
            m_reg <= (OTHERS => '0');

            --bus declaration--|
            data_bus <= (OTHERS => '0');

            --program counter--|
            pc <= (OTHERS => '0');
            ctrl_pc_inc <= '0';

            pc_h <= (OTHERS => '0');
            pc_l <= (OTHERS => '0');
            pc_load_h <= '0';
            pc_load_l <= '0';

            --alu--|
            alu_reg_a <= (OTHERS => '0');
            alu_reg_b <= (OTHERS => '0');
            alu_in_a <= (OTHERS => '0');
            alu_in_b <= (OTHERS => '0');

            alu_result <= (OTHERS => '0');

            f_overflow <= '0';
            f_zero <= '0';
            f_parity <= '0';
            f_sign <= '0';
            f_comp <= '0';

            ctrl_alu <= (OTHERS => '0');
            --control unit--|

            x <= (OTHERS => '0');
            y <= (OTHERS => '0');
           z <= (OTHERS => '0');
        END IF;
    END PROCESS;
```  
And now the async reset is handled in a much simpler way - the signals used in a process are just resetted at the beginning of the process if the asynchronous reset is set.
