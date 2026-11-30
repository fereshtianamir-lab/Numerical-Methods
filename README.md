# Numerical Methods in Electromagnetics

MATLAB projects from my master's coursework in computational electromagnetics: finite-difference time-domain (FDTD), finite-difference (FDM) and finite-element (FEM) methods.
The `.m` files are the original, unmodified scripts. Each folder has a README with the method, parameters, results and notes on the code, plus animations where useful.

![2-D FDTD with PML](FDTD/2D_FDTD_PML/media/fdtd_2d_pml_3d.gif)

## FDTD — Finite-Difference Time-Domain
| Folder | Topic |
|---|---|
| [1D_FDTD](FDTD/1D_FDTD) | 1-D plane-wave propagation (Ex, Hy) with a two-step absorbing boundary |
| [2D_FDTD_TMz_Ez](FDTD/2D_FDTD_TMz_Ez) | 2-D TMz propagation from a point source, with a lossy dielectric rod |
| [2D_FDTD_line_source](FDTD/2D_FDTD_line_source) | 2-D TMz plane waves from a line source (parallel-plate region) |
| [2D_FDTD_PML](FDTD/2D_FDTD_PML) | 2-D TMz with a graded perfectly-matched absorbing layer |

## FDM — Finite-Difference Method
| Folder | Topic |
|---|---|
| [Laplace_strip_line_impedance](FDM/Laplace_strip_line_impedance) | Shielded strip line: capacitance and Z0 from a Gauss–Seidel Laplace solver |
| [Wave_equation_explicit](FDM/Wave_equation_explicit) | 1-D wave equation with an explicit central-difference scheme |

## FEM — Finite-Element Method
| Folder | Topic |
|---|---|
| [Laplace_triangular_elements](FEM/Laplace_triangular_elements) | Laplace equation on a triangular region with linear triangular elements |
| [Waveguide_cutoff_TM11](FEM/Waveguide_cutoff_TM11) | TM11 waveguide cutoff estimate (Helmholtz eigenproblem) |

## Gallery
Click an animation to open its folder; each caption links to the MP4 version.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="FDTD/1D_FDTD"><img src="FDTD/1D_FDTD/media/fdtd_1d_propagation.gif" alt="1-D FDTD" width="100%"></a><br>
      <b>1-D FDTD:</b> Ex/Hy wave from a hard sine source, two-step ABC<br>
      <a href="FDTD/1D_FDTD/media/fdtd_1d_propagation.mp4">▶ MP4</a>
    </td>
    <td align="center" width="50%">
      <a href="FDTD/2D_FDTD_TMz_Ez"><img src="FDTD/2D_FDTD_TMz_Ez/media/fdtd_2d_propagation_3d.gif" alt="2-D FDTD TMz" width="100%"></a><br>
      <b>2-D FDTD (TMz):</b> point source scattering off a lossy rod (εr = 4, σ = 1 S/m)<br>
      <a href="FDTD/2D_FDTD_TMz_Ez/media/fdtd_2d_propagation_3d.mp4">▶ MP4</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="FDTD/2D_FDTD_line_source"><img src="FDTD/2D_FDTD_line_source/media/fdtd_2d_line_source_3d.gif" alt="2-D FDTD line source" width="100%"></a><br>
      <b>2-D FDTD (TMz):</b> line-source plane waves in a parallel-plate region<br>
      <a href="FDTD/2D_FDTD_line_source/media/fdtd_2d_line_source_3d.mp4">▶ MP4</a>
    </td>
    <td align="center" width="50%">
      <a href="FDTD/2D_FDTD_PML"><img src="FDTD/2D_FDTD_PML/media/fdtd_2d_pml_3d.gif" alt="2-D FDTD with PML" width="100%"></a><br>
      <b>2-D FDTD (TMz):</b> short line source absorbed by a 20-cell graded PML<br>
      <a href="FDTD/2D_FDTD_PML/media/fdtd_2d_pml_3d.mp4">▶ MP4</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="FDM/Laplace_strip_line_impedance"><img src="FDM/Laplace_strip_line_impedance/media/laplace_microstrip_convergence.gif" alt="FDM Laplace strip line" width="100%"></a><br>
      <b>FDM Laplace:</b> Gauss–Seidel convergence of a shielded strip line (Z0 = 63.5 Ω)<br>
      <a href="FDM/Laplace_strip_line_impedance/media/laplace_microstrip_convergence.mp4">▶ MP4</a>
    </td>
    <td align="center" width="50%">
      <a href="FDM/Wave_equation_explicit"><img src="FDM/Wave_equation_explicit/media/wave_explicit.gif" alt="FDM explicit wave equation" width="100%"></a><br>
      <b>FDM wave equation:</b> explicit scheme at r = 1 vs. exact sin(πx)cos(πt)<br>
      <a href="FDM/Wave_equation_explicit/media/wave_explicit.mp4">▶ MP4</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="FEM/Laplace_triangular_elements"><img src="FEM/Laplace_triangular_elements/media/fem_laplace_triangle.png" alt="FEM Laplace triangular elements" width="100%"></a><br>
      <b>FEM Laplace:</b> potential on a triangle with 16 linear elements (still image)
    </td>
    <td align="center" width="50%"></td>
  </tr>
</table>

## Running the code
The scripts run in MATLAB; the FDM and FEM scripts were also checked in GNU Octave. Some FDTD scripts use `moviein`/`getframe`, which are deprecated in recent MATLAB versions.
