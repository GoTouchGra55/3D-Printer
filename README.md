# 3D-Printer

_A custom CoreXY printer built on hopes, dreams, and engineering._

![Status](https://img.shields.io/badge/status-In%20Development-orange) ![License](https://img.shields.io/badge/license-MIT-blue) ![Category](https://img.shields.io/badge/Category-3D%20Printer-green)

**3D Printer** is a custom, open-source CoreXY FDM printer designed as a long-term mechanical engineering project.

Featuring a build volume of 220 × 220 × 220 mm, the design prioritizes structural rigidity, serviceability, and mechanical simplicity.

## Features

- Automatic bed-leveling using BLTouch
- Independent dual Z motors
- Fully open source design

# Design

<img width="522" height="519" alt="image" src="https://github.com/user-attachments/assets/8236b499-7eff-4a57-bf40-7f77be89cf1d" />

### CAD: [View the Onshape Assembly](https://cad.onshape.com/documents/814f00a96625afa50641f377/w/3e92eb25b0f4f9822f646899/e/8a291471b400e028a3a64fde?renderMode=0&uiState=6b14fc8258b78121d1cb6ff0)

## Assembly guide

> Refer to the Onshape assembly for component placement and assembly order.

## ⚠️ Warning

> Double-check polarity of capacitors and power input before powering the board. Otherwise you've made a fancy bomb :D

## Bill of Materials
| Name                   | Purpose                         | Quantity | Total Cost (USD) | Distributor              |
| ---------------------- | ------------------------------- | -------: | ---------------: | ------------------------ |
| GT2 idler              | For movement                    |        8 |           $25.24 | Daraz Nepal              |
| GT2 belt               | For movement                    |        1 |           $10.99 | Daraz Nepal              |
| GT2 pulley             | For steppers                    |        2 |            $1.57 | Daraz Nepal              |
| LM10UU Bearings        | For linear movement             |        8 |           $18.49 | Daraz Nepal              |
| LM12UU Bearings        | For linear movement             |        4 |           $11.99 | Daraz Nepal              |
| Linear Shaft (300mm)   | For linear movement (12mm)      |        4 |           $67.98 | Daraz Nepal              |
| Linear Shaft (500mm)   | For linear movement (10mm)      |        2 |           $27.06 | Daraz Nepal              |
| Linear Shaft (330mm)   | For linear movement (10mm)      |        2 |           $19.10 | Daraz Nepal              |
| 2040 Extrusion         | Printer frame                   |        1 |            $3.76 | Aliexpress               |
| 2020 Extrusion         | Printer frame                   |        9 |          $21.88  | Aliexpress               |
| 3-Way Connector        | To connect corners of extrusion |        8 |           $17.53 | Daraz Nepal              |
| Printing Materials     | Requirement                     |        1 |           $100.5 | Printing Legion          |
|                        |                                 |  Total   |          $326.09 | Without Shipping         |

Also see [BOM](BOM.csv)

> Linear rods are super expensive in Nepal due to import taxes imposed on them. I can't really source them otherwise. So, the listed price is the most optimized the BOM can be. It can't go lower than this.
> I also already have all the parts. So, this is merely a BOM for people wanting to utilize my design. I don't the funds.

## Note

> This was originally designed to be used with a custom VULKAN-MK1 board I made previously. So, the CAD enclosure may be incorrect for your preferred board. I will be making VULKAN-MK2 in the future. After that I will rework this repo and add links to all the components used together along with the corrected CAD.

## License

Released under the [MIT License](/LICENSE).

## Author 🧑‍💻

### [Shaurya Tamang](https://shauryatamang.netlify.app/)
