# WebRISC-V Introduction
WebRISC-V is a graphical processor simulator and assembly code editor built for the [RISC-V instruction set architecture](https://content.riscv.org/wp-content/uploads/2017/05/riscv-spec-v2.2.pdf), suitable for teaching how assembly level code is executed on various microarchitectures.

The following sections serve as an introduction to the main features of WebRISC-V.

## Simulator Controls
The header within WebRISC-V contains all of the relevant actions for controlling the simulator.

### Commands
#### Schema Commands
<p align="left">
    &emsp;&emsp;
    <img height="90" src="https://github.com/Mariotti94/WebRISC-V/blob/master/docs/images/cmd_schema.png?raw=true"/>
</p>

* **Load Programs**: Switch to the Editor Commands and open the Editor Panel.
* **Pipeline in New Window**: Open the pipeline schema by itself in a new window.
* **System Reset**: Reset the simulator state.
* **Execute All**: In case of loaded program, execute all the instructions.
* **Step Forward**: In case of loaded program, proceed to the next clock cycle.
* **Step Back**: In case of loaded program, return to the previous clock cycle.

#### Editor Commands
<p align="left">
    &emsp;&emsp;
    <img height="90" src="https://github.com/Mariotti94/WebRISC-V/blob/master/docs/images/cmd_editor.png?raw=true"/>
</p>

* **Example List**: Load into the Assembly Editor one of the sample programs.
* **Clear Textbox**: Clear the Assembly Editor.
* **Load into Memory**: Assemble the directives and instructions in the Assembly editor for execution.
* **Return to pipeline**: Switch to the Schema Commands and open the Schema Panel.

### Execution Options
<p align="left">
    &emsp;&emsp;
    <img height="90"src="https://github.com/Mariotti94/WebRISC-V/blob/master/docs/images/opt_exc.png?raw=true"/>
</p>

* **Architecture**: Choose the ISA of the pipeline.
* **Forwarding**: Choose if the pipeline uses forwarding.
* **Branch Hazard Handling**: Choose if the pipeline flushes or executes the instruction after a control hazard.

### Visualization Options
<p align="left">
    &emsp;&emsp;
    <img height="90" src="https://github.com/Mariotti94/WebRISC-V/blob/master/docs/images/opt_vis.png?raw=true"/>
</p>

* **Popup Elements on Hover**: Choose if the pipeline schema should visualize its architecural elements on hover.
* **Show Data Path**: Choose if the pipeline schema should show the data wires.
* **Show Control Path**: Choose if the pipeline schema should show the control wires.
* **Data Memory**: Choose to visualize the Data Memory addresses ordered from Lower to Upper bytes or viceversa.

## Execution Status Panel
<p align="left">
    <img width="350" src="https://github.com/Mariotti94/WebRISC-V/blob/master/docs/images/sts_exc.png?raw=true"/>
</p>

### Current State Box
WebRISC-V displays the execution state, such as the current cycle of the execution and the state of the pipeline stages.
It also displays buttons for opening other execution relevant panels:
* **Execution Table**
* **Console**

### Instruction Memory Tab
<p align="left">
    &emsp;
    <img width="300" src="https://github.com/Mariotti94/WebRISC-V/blob/master/docs/images/instr_mem.png?raw=true"/>
</p>

The instruction memory tab provides a view of the assembled instructions.
It shows their memory address, type and structural components.
During execution, it also displays the current stage and state of the instructions.
### Data Memory Tab
<p align="left">
    &emsp;
    <img width="605" src="https://github.com/Mariotti94/WebRISC-V/blob/master/docs/images/data_mem.png?raw=true"/>
</p>

The data memory tab provides a view into the entire addressable address space.
Navigating the memory may be done through the display of the entire Data memory, of a segment of the memory, or a selected range of memory addresses.

### Registers Tab
<p align="left">
    &emsp;
    <img width="300" src="https://github.com/Mariotti94/WebRISC-V/blob/master/docs/images/reg.png?raw=true"/>
</p>

The registers tab provides a view into the entire register file.

## Editor Panel
<p align="left">
    <img width="1000" src="https://github.com/Mariotti94/WebRISC-V/blob/master/docs/images/editor.png?raw=true"/>
</p>

The editor panel displays on the left a simple manual for the selected Architecture.
It details and explains the available instructions, directives and syscalls.
WebRISC-V is bundled with simple examples of RISC-V assembly programs, which can be found at the `Example List` command.

## Schema Panel
<p align="left">
    <img width="1000" src="https://github.com/Mariotti94/WebRISC-V/blob/master/docs/images/schema.png?raw=true"/>
</p>

The schema panel is where WebRISC-V displays its view of the currently selected pipeline, as well as additional information relevant to its architectural elements.

## Execution Table Window
<p align="left">
    <img src="https://github.com/Mariotti94/WebRISC-V/blob/master/docs/images/exc_tbl.png?raw=true"/>
</p>

WebRISC-V includes the possibility of displaying a chart showing which instructions resided in which pipeline stage for each cycle.
Here we introduced a practical way to visualize the `loop case` by automatically squashing the cycles of the loop in the diagram, but without losing the precise accounting of the executed cycles.
This makes for easier comparisons with pencil-and-paper approaches.

## Console Window
<p align="left">
    <img src="https://github.com/Mariotti94/WebRISC-V/blob/master/docs/images/console.png?raw=true"/>
</p>

WebRISC-V includes an I/O console that, in case of the relevant syscalls, permits input or displays output.
