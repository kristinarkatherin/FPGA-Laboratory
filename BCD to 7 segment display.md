## BCD to 7 Segment Display Decoder
## REG NUM :212226370001
## NAME : Kristina R Katherin
## AIM
To design and simulate a BCD to 7-segment display decoder using Verilog and display digits on the Boolean Board.
## TOOLS REQUIRED
Vivado Design Suite Boolean Board (Spartan-7 FPGA) USB Cable
## THEORY
```
S2 S1 S0	Output
0  0  0	   d0
0  0  1	   d1
0  1  0	   d2
0  1  1	   d3
1  0  0	   d4
1  0  1	   d5
1  1  0	   d6
1  1  1	   d7
```
A BCD-to-7-segment decoder converts a 4-bit BCD number into a pattern that lights up the 7-segment LED display. The 7 segments are named: a, b, c, d, e, f, g → represented as seg[6:0] Example: Digit 0 → 1000000 (segments lit except g)
## VERILOG PROGRAM
```
module sevensegment(
    input [3:0] segin,
    output reg [6:0] segout,
    output reg [3:0] an
);
    always @(*) begin
        an = 4'b1110;
        case(segin)
            4'd0: segout = 7'b1000000;
            4'd1: segout = 7'b1111001;
            4'd2: segout = 7'b0100100;
            4'd3: segout = 7'b0110000;
            4'd4: segout = 7'b0011001;
            4'd5: segout = 7'b0010010;
            4'd6: segout = 7'b0000010;
            4'd7: segout = 7'b1111000;
            4'd8: segout = 7'b0000000;
            4'd9: segout = 7'b0010000;
            default: segout = 7'b1111111;
        endcase
    end
endmodule
```
## TESTBENCH
```
module sevenseg_tb;
reg [3:0]segin_tb;
wire [6:0]segout_tb;

sevensegment uut (.segin(segin_tb),
                  .segout(segout_tb)
                  );
initial 
    begin 
    segin_tb=4'd0;
    #100
    segin_tb=4'd1;
    #100
    segin_tb=4'd2;
    #100
    segin_tb=4'd3;
    #100
    segin_tb=4'd4;
   #100
    segin_tb=4'd5;
    #100
    segin_tb=4'd6;
    #100
    segin_tb=4'd7;
    #100
    segin_tb=4'd8;
    #100
    segin_tb=4'd9;
    end
endmodule

```

## XDC FILE (Boolean Board)
```
set_property CFGBVS VCCO [current_design]
set_property CONFIG_VOLTAGE 3.3 [current_design]

set_property -dict {PACKAGE_PIN V2 IOSTANDARD LVCMOS33} [get_ports {segin[0]}]
set_property -dict {PACKAGE_PIN U2 IOSTANDARD LVCMOS33} [get_ports {segin[1]}]
set_property -dict {PACKAGE_PIN U1 IOSTANDARD LVCMOS33} [get_ports {segin[2]}]
set_property -dict {PACKAGE_PIN T2 IOSTANDARD LVCMOS33} [get_ports {segin[3]}]

set_property -dict {PACKAGE_PIN D5 IOSTANDARD LVCMOS33} [get_ports {an[0]}]
set_property -dict {PACKAGE_PIN C4 IOSTANDARD LVCMOS33} [get_ports {an[1]}]
set_property -dict {PACKAGE_PIN C7 IOSTANDARD LVCMOS33} [get_ports {an[2]}]
set_property -dict {PACKAGE_PIN A8 IOSTANDARD LVCMOS33} [get_ports {an[3]}]

set_property -dict {PACKAGE_PIN D7 IOSTANDARD LVCMOS33} [get_ports {segout[0]}]
set_property -dict {PACKAGE_PIN C5 IOSTANDARD LVCMOS33} [get_ports {segout[1]}]
set_property -dict {PACKAGE_PIN A5 IOSTANDARD LVCMOS33} [get_ports {segout[2]}]
set_property -dict {PACKAGE_PIN B7 IOSTANDARD LVCMOS33} [get_ports {segout[3]}]
set_property -dict {PACKAGE_PIN A7 IOSTANDARD LVCMOS33} [get_ports {segout[4]}]
set_property -dict {PACKAGE_PIN D6 IOSTANDARD LVCMOS33} [get_ports {segout[5]}]
set_property -dict {PACKAGE_PIN B5 IOSTANDARD LVCMOS33} [get_ports {segout[6]}]
```

## PROCEDURE
1.	Open Vivado Design Suite and create a new RTL project for the Boolean Board – Spartan-7 FPGA.
2.	Create and add the sevensegment Verilog design file containing the BCD-to-7-segment decoder and anode control.
3.	Create and add the testbench file and simulate the design using inputs from 0 to 9.
4.	Verify the 7-segment output patterns and anode signal in the simulation waveform.
5.	Add the XDC constraint file and assign the four input switches to segin[3:0], the seven segment outputs to segout[6:0], and the anode signals to an[3:0].
6.	Set sevensegment as the top module.
7.	Run Synthesis and check for errors.
8.	Run Implementation and generate the Bitstream.
9.	Program the Boolean Board using the generated bitstream.
10.	Change the four input switches and verify that the corresponding decimal digit from 0 to 9 is displayed on the 7-segment display.

## OUTPUT
<img width="1090" height="595" alt="image" src="https://github.com/user-attachments/assets/d3b67f6e-b0ce-4e84-a581-af99461cedaf" />

## RESULT
The BCD to 7-segment decoder is successfully designed and implemented. The Boolean board correctly displayed decimal digits (0–9) based on the BCD input from switches.           

