# EC311-Final-Project
# Wall Street Trading Clock and Hardware Paper-Trading Terminal  
**[Team Name]**  
Caleb [Last Name], Dylan [Last Name], Lincoln [Last Name], Matthew [Last Name], Radomir [Last Name]  

A real-time FPGA market terminal and paper-trading engine featuring live UART market data streaming, multi-timeframe price charting, and a custom 640x480 VGA dashboard rendered entirely in Verilog without a soft-core processor. The Nexys A7 ingests historical SPY, QQQ, and DIA price ticks from a Python host to track NYSE market hours, dynamically scale intraday charts, and execute fractional-share buy/sell orders via physical switches and a USB keyboard. Validated through automated Icarus Verilog testbenches and Vivado hardware synthesis, the system delivers low-latency visual telemetry alongside a live 7-segment market countdown.  

Code available at: [GitHub Link]
