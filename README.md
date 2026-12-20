[C:\KiCad](../README.md) / **projects**

# KiCad Projects

## Projects index

One line per project, from the first paragraph of its README. Generated from the atlas map; to refresh run
`scan.py readme-index` in C:\atlas and replace this table with the one in `drafts\readme-index\KiCad-projects-README.md`.

| Project | What it is | Status · last activity |
|---|---|---|
| [5V regulator](5V%20regulator/README.md) | KiCad 5 V regulator board (learning project). | Dormant · 2026-10-29 |
| [BreadboardPowerSupply](BreadboardPowerSupply/README.md) | Double-sided PCB for a 5V power supply. You will be able to use this power supply to power your breadboard Arduino projects, or any project that requires a 5V power supply. As an input to your power s... | Dormant · 2026-10-19 |
| [kicad-bom-scripts-master](kicad-bom-scripts-master/README.md) | Leftover of the third-party KiCad BOM scripts collection. | Dormant · 2026-10-29 |
| [kicad-oil-level-sensor](kicad-oil-level-sensor/README.md) | KiCad PCBs for the oil level sensor test: sensor board and relay board. | Dormant · 2026-10-29 |
| [LCD-Rpi3-HAT](LCD-Rpi3-HAT/README.md) | -	Raspberry 3 HAT -	IO pin expander MCP23017-E_sp -	5 buttons: L,R,U,D, Enter -	3 led indicator -	LCD 4bit data | Archived · 2020-01-02 |
| [learning](learning/README.md) | KiCad learning exercises (making a new footprint). | Dormant · 2026-10-29 |
| [LED and Resistor board](LED%20and%20Resistor%20board/README.md) | KiCad LED and resistor practice board. | Dormant · 2026-10-29 |
| [mcp_connection_test](mcp_connection_test/README.md) | KiCad test project used to check the KiCad MCP server connection. | Dormant · 2026-10-29 |
| [Multi-Function-Shield](Multi-Function-Shield/README.md) | -	Raspberry 3 HAT -	IO pin expander MCP23017-E_sp -	5 buttons: L,R,U,D, Enter -	3 led indicator -	LCD 4bit data | Archived · 2020-01-02 |
| [MyFirstKiCadProject](MyFirstKiCadProject/README.md) | First KiCad project (tutorial). | Dormant · 2026-10-29 |
| [Plugins](Plugins/README.md) | Third-party KiCad plugins (InteractiveHtmlBom). | Dormant · 2026-10-29 |
| [RaspberryPIFullStackHAT](RaspberryPIFullStackHAT/README.md) | KiCad Raspberry Pi HAT with DHT22 sensor (full-stack demo). | Dormant · 2026-10-29 |
| [RaspPi3TemplateHAT](RaspPi3TemplateHAT/README.md) | KiCad Raspberry Pi 3 HAT template (board outline, GPIO header). | Dormant · 2026-10-29 |
| [slike](slike/README.md) | Images for KiCad learning notes (design process, Gerber/drill export, logos). | Dormant · 2026-10-29 |


<img src="slike/kicad logo.png" style="zoom:50%;" />

<img src="slike/open source HW logo.png" style="zoom:50%;" />

[TOC]

## Shematics Design Process

![ShematicDesignProcess](slike/ShematicDesignProcess.png)

### 1 Setup

#### 1 Setup

#### 2 Symbols

#### 3 AAA - arange, annotate, associate

#### 4 Wire

#### 5 Nets

#### 6 Electrical Rules Check

#### 7 Comments

#### 8 Netlist

## PCB Design Process

![PCBDesignProcess](slike/PCBDesignProcess.png)

#### 1 Setup

#### 2 Outline and constraints

#### 3 Place components

#### 4 Route

#### 5 Copper Fillse

#### 6 Design Rules Check

#### 7 Manufacture

7.a) Create Gerber Files

<img src="slike/PCB Design Gerber Files.png" alt="PCB Design Gerber Files" style="zoom: 80%;" />

7.b) Create Drill Files

<img src="slike/PCB Design Drill Files.png" alt="PCB Design Drill Files" style="zoom:80%;" />

7.c) Validate Files: 

- compress gerber folder
- upload and check: https://www.gerblook.org/

7.d) pcbway OshPark



### Plugins List

#### InteractiveHtmlBom

Create Folder and copy plugin to this directory

```
C:\Users\crtom\AppData\Roaming\kicad\scripting\plugins
```

#### Imgui - KiSymGen

KiSymGen is a cross platform utility enabling users to generate kicad schematic symbols using a graphical tool. KiSymGen is developed based on imgui and GLFW3.

Build On windows.

Tested with visual studio 2017.

- Navigate to the kisymgen folder.

- Double click on the kisymgen.sln file which should open the project in visual studio.

- Build the project and run.

  #### KiCAD Step UP - to use in FreeCAD

## Projects

###	LCD-Rpi3-HAT

-	[Readme](LCD-Rpi3-HAT/readme.md)
-	[Folder](LCD-Rpi3-HAT)
-	[KiCad Project](LCD-Rpi3-HAT/LCD-Rpi3-HAT.pro)

###	Multi-Function-Shield

-	[Readme](Multi-Function-Shield/readme.md)
-	[Folder](Multi-Function-Shield)
-	[KiCad Project](Multi-Function-Shield/Multi-Function-Shield.pro)

###	RaspberryPIFullStackHAT

-	Readme Link
-	KiCad Project Link
-	Folder Link

---

[↑ Up to C:\KiCad](../README.md)
