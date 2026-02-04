# Testing with Simulation  
On this page are the simulated tests documented with the code of the used testbenches.  
In order to reduce the amount of time spent on troubleshooting every single part such as the ALU, the PC, etc. are being simulated.  
For simple recreation click on the [Complete Testbench Code](#complete-testbenches) url at the end of every section and follow the instructions.

## Simulations  
[Alu Simulation](#alu-simulation)  
[PC Simulation](#pc-simulation)  


## Alu Simulation
It is possible that you have to comment some unused code of the entire main.vhd but vivado gives you errors where that would be neccessary.  
In order to simulate the ALU and ONLY the ALU you have to declare the in and outputs as ports in the testbench as followed:
```vhdl  
alu_reg_a : in std_logic_vector (7 downto 0);    --alu reg 1
alu_reg_b : in std_logic_vector (7 downto 0);    --alu reg 2
alu_result : out std_logic_vector (7 downto 0);  --alu output - dependant what operation is being made
ctrl_alu : in std_logic_vector (2 downto 0)    --alu control register - gets filled by CU with OP-Code
```  
Remember that the last port declaration has to be without a semicolon.  
<br>
Then you declare your signals as in any other simulation:  
```vhdl  
-- Signal declarations
    signal clk : std_logic := '0';
    signal reset : std_logic := '0';
    signal data_in : std_logic_vector(7 downto 0) := (others => '0');
    signal data_out : std_logic_vector (7 downto 0) := (others => '0');
    
    signal alu_reg_a : std_logic_vector(7 downto 0) := "00000000";
    signal alu_reg_b : std_logic_vector(7 downto 0) := "00000000";
    signal alu_result : std_logic_vector (7 downto 0) := "00000000";
    signal ctrl_alu : std_logic_vector (2 downto 0) := "000";
```  
followed by the clock generation (alu is not clocked but a clock is still needed to simulate the behavior because every register of the cpu, etc. is clocked) and the initialization of the DUT.  
```vhdl  
begin

    --Clock generation
    clk <= not clk after 10 ns;

    -- Instantiate Unit Under Test (UUT)
    uut: waelderMain
        port map (
            clk => clk,
            reset => reset,
            
            alu_reg_a => alu_reg_a,
            alu_reg_b => alu_reg_b,
            alu_result => alu_result,
            ctrl_alu => ctrl_alu
        );
```  
And after that the stimulus can be simulated. We want to cover every possible outcome to see if every operation (arithmetical and logical) and every flag is working correctly. At the beginning the reset is being set in order to prevent undefined states of ports and signals.
```vhdl  
 -- Stimulus process
    stim_proc: process
    begin
        -- Initialization
        wait for 10 ns;
        reset <= '1';
        wait for 20 ns;
        reset <= '0';
        
        
        --ADD test
        ctrl_alu <= "000";
        alu_reg_a <= "01000101";
        alu_reg_b <= "00000001";
        wait for 20 ns;
        --SUB test
        ctrl_alu <= "001";
        wait for 20 ns;
        --AND test
        ctrl_alu <= "010";
        wait for 20 ns;
        --OR test
        ctrl_alu <= "011";
        wait for 20 ns;
        --NOT test
        ctrl_alu <= "100";
        wait for 20 ns;
        --XOR test
        ctrl_alu <= "101";
        wait for 20 ns;
        --ADD test with overflow
        ctrl_alu <= "000";
        alu_reg_b <= "01111111";
        wait for 20 ns;
        --SUB test overflow
        alu_reg_a <= "10000101";
        ctrl_alu <= "001";

        wait;
    end process;
```  

<br>  

[Alu complete testbench](#alu-complete-testbench)
<br>

## PC Simulation
The PC simulation is rather short because the pc is simply just counting up every clock cycle and set to 0 after a reset.  




# Complete Testbenches  
[ALU](#alu-complete-testbench)  
[PC](#pc-complete-testbench)  


## Alu Complete Testbench
```vhdl  
--for ALU testing purposes only
--In order to test the ALU and only the ALU, the alu_reg_a and b, alu_result and 
--ctrl_alu have to be declared as ports as followed and the signals have to be removed (commented):
--for alu testing purposes only--
--alu_reg_a : in std_logic_vector (7 downto 0);    --alu reg 1
--alu_reg_b : in std_logic_vector (7 downto 0);    --alu reg 2
--alu_result : out std_logic_vector (7 downto 0);  --alu output - dependant what operation is being made
--ctrl_alu : in std_logic_vector (2 downto 0)    --alu control register - gets filled by CU with OP-Code
--

library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.STD_LOGIC_ARITH.ALL;
use IEEE.STD_LOGIC_UNSIGNED.ALL;
use IEEE.NUMERIC_STD.ALL;

entity waelderMain_tb is
end waelderMain_tb;

architecture Behavioral of waelderMain_tb is

    -- Component declaration
    component waelderMain
        port (
            clk : in std_logic;
            reset : in std_logic;
            
            alu_reg_a : in std_logic_vector (7 downto 0);    --alu reg 1
            alu_reg_b : in std_logic_vector (7 downto 0);    --alu reg 2
            alu_result : out std_logic_vector (7 downto 0);  --alu output - dependant what operation is being made
            ctrl_alu : in std_logic_vector (2 downto 0)    --alu control register - gets filled by CU with OP-Code
        );
    end component;

    -- Signal declarations
    signal clk : std_logic := '0';
    signal reset : std_logic := '0';
    signal data_in : std_logic_vector(7 downto 0) := (others => '0');
    signal data_out : std_logic_vector (7 downto 0) := (others => '0');
    
    signal alu_reg_a : std_logic_vector(7 downto 0) := "00000000";
    signal alu_reg_b : std_logic_vector(7 downto 0) := "00000000";
    signal alu_result : std_logic_vector (7 downto 0) := "00000000";
    signal ctrl_alu : std_logic_vector (2 downto 0) := "000";

begin

    --Clock generation
    clk <= not clk after 10 ns;

    -- Instantiate Unit Under Test (UUT)
    uut: waelderMain
        port map (
            clk => clk,
            reset => reset,
            
            alu_reg_a => alu_reg_a,
            alu_reg_b => alu_reg_b,
            alu_result => alu_result,
            ctrl_alu => ctrl_alu
        );

    -- Stimulus process
    stim_proc: process
    begin
        -- Initialization
        wait for 10 ns;
        reset <= '1';
        wait for 20 ns;
        reset <= '0';
        
        
        --ADD test
        ctrl_alu <= "000";
        alu_reg_a <= "01000101";
        alu_reg_b <= "00000001";
        wait for 20 ns;
        --SUB test
        ctrl_alu <= "001";
        wait for 20 ns;
        --AND test
        ctrl_alu <= "010";
        wait for 20 ns;
        --OR test
        ctrl_alu <= "011";
        wait for 20 ns;
        --NOT test
        ctrl_alu <= "100";
        wait for 20 ns;
        --XOR test
        ctrl_alu <= "101";
        wait for 20 ns;
        --ADD test with overflow
        ctrl_alu <= "000";
        alu_reg_b <= "01111111";
        wait for 20 ns;
        --SUB test overflow
        alu_reg_a <= "10000101";
        ctrl_alu <= "001";

        wait;
    end process;

end Behavioral;
```  

## PC Complete Testbench
```vhdl  
--for PC testing purposes only
--In order to test the PC and only the PC, the ctrl_pc_inc has
--to be declared as a port as followed and the signals have to be removed (commented):
--ctrl_pc_inc : in std_logic
--

library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.STD_LOGIC_ARITH.ALL;
use IEEE.STD_LOGIC_UNSIGNED.ALL;
use IEEE.NUMERIC_STD.ALL;


entity waelderPC_tb is
end waelderPC_tb;

architecture Behavioral of waelderPC_tb is

 -- Component declaration
    component waelderMain
        port (
            clk : in std_logic;
            reset : in std_logic;
            
            ctrl_pc_inc : in std_logic
            );
    end component;

    -- Signal declarations
    signal clk : std_logic := '0';
    signal reset : std_logic := '0';
    
    signal ctrl_pc_inc : std_logic := '0';

begin

    --Clock generation
    clk <= not clk after 10 ns;

    -- Instantiate Unit Under Test (UUT)
    uut: waelderMain
        port map (
            clk => clk,
            reset => reset,
            
            ctrl_pc_inc => ctrl_pc_inc
        );

    -- Stimulus process
    stim_proc: process
    begin
        -- Initialization
        wait for 10 ns;
        reset <= '1';
        wait for 20 ns;
        reset <= '0';
        wait for 20ns;
        --inc pc
        ctrl_pc_inc <= '1';
        wait for 20ns;
        ctrl_pc_inc <= '0';
        wait for 20ns;
        --inc pc
        ctrl_pc_inc <= '1';
        wait for 20ns;
        ctrl_pc_inc <= '0';
        wait for 100ns; --wait longer
        --inc pc
        ctrl_pc_inc <= '1';
        wait for 20ns;
        ctrl_pc_inc <= '0';
        wait for 20ns;
        --inc pc
        ctrl_pc_inc <= '1';
        wait for 20ns;
        ctrl_pc_inc <= '0';
        
        

        wait;
    end process;

end Behavioral;

```  
