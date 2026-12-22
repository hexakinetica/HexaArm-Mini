<p align="center">
  <img src="docs/banner.jpg" width="100%" alt="HexaArm Mini: a desktop arm you print yourself">
</p>

HexaArm Mini is a six-axis desktop arm you can print and build yourself. It runs on stepper motors with MKS drivers, strain-wave gears and a CAN bus.

| | |
|---|---|
| Axes | 6 |
| Workspace | 600 mm; longer or shorter links change it |
| Printer | 200 × 200 × 250 mm bed is enough |
| Drivers | MKS SERVO42D and SERVO57D |
| Bus | CAN |
| Version | 2.02, simpler to build than the first version of early 2026 |

<p align="center">
  <img src="docs/views.jpg" width="100%" alt="HexaArm Mini in three poses">
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/shoulder.jpg" alt="The shoulder joint of the Mini"></td>
    <td width="50%"><img src="docs/wrist.jpg" alt="The wrist of the Mini"></td>
  </tr>
  <tr>
    <td valign="top">The motor housings have honeycomb vents.</td>
    <td valign="top">The wrist holds the tool below the forearm.</td>
  </tr>
</table>

## Files

| Folder | What is inside |
|---|---|
| [`HAMM_3D_print/`](HAMM_3D_print) | Parts to print, sorted by axis (3MF) |
| [`HAMM_CAD_light/`](HAMM_CAD_light) | Light model for a quick look (STEP, 12 MB) |
| [`HAMM_CAD/`](HAMM_CAD) | Full model (STEP, 88 MB) |
| [`HAMM_URDF/`](HAMM_URDF) | Robot description with meshes, for ROS and simulation |
| [`HAMM_docs/`](HAMM_docs) | Manual of the MKS motor drivers |

## Software

[HexaStudio](https://github.com/hexakinetica/HexaStudio) teaches and runs the arm.

## Licence

The hardware and its documents: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Software: [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html).

<br>

<p align="center">
  <a href="https://www.hexakinetica.com">hexakinetica.com</a> &nbsp;·&nbsp;
  <a href="https://www.youtube.com/@hexakinetica">YouTube</a> &nbsp;·&nbsp;
  <a href="mailto:contact@hexakinetica.com">contact@hexakinetica.com</a>
</p>
