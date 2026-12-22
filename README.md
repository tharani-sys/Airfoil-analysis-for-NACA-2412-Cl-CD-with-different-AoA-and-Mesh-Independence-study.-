# NACA 2412 airfoil: angle-of-attack sweep and mesh independence study (ANSYS Fluent)

2D steady CFD of a NACA 2412 airfoil in ANSYS Fluent with a C-type computational domain. The study has two parts: a lift and drag sweep over angle of attack, and a grid convergence (GCI) study at 12.4 deg.

![Mesh independence](NACA2412_Mesh_Independence_Graphs.png)

## Mesh independence at 12.4 deg (GCI)
| Mesh | Cells | CL | CD |
|---|---|---|---|
| Coarse | 100,000 | 1.3990 | 0.02442 |
| Medium | 200,000 | 1.4155 | 0.02325 |
| Fine | 400,000 | 1.4183 | 0.02302 |
| Extrapolated | - | 1.4188 | 0.02296 |

- Monotonic convergence for both coefficients, observed order about 5.2 for CL and 4.6 for CD.
- GCI of the fine mesh: 0.048% for CL and 0.334% for CD.
- Fine-mesh CL is 4.3% above the experimental value used for comparison (1.36, Seetharam). Fine-mesh CD is 22% above the experimental value (0.01882), so drag is not validated by this study.

## Angle-of-attack sweep
CL and CD at 0 to 14 deg are listed with pressure and velocity contours in `results2412.docx`.

## Files
| File | Content |
|---|---|
| `NACA2412_Mesh_Independence_GCI (1).xlsx` | GCI calculation (inputs and results) |
| `NACA2412_Mesh_Independence_Graphs.png` | CL and CD against mesh size |
| `results2412.docx` | Sweep results with contours |
| `*.wbpj` | ANSYS Workbench project files |

## Follow-up
A later, more detailed study of the Eppler E387 at low Reynolds number, with transition modelling, validation against wind-tunnel data and a Gurney flap study: https://github.com/tharani-sys/e387-gurney-flap-cfd-
