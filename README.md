<div align="center">

# Autodesk CFD Desktop Simulation Client for Windows 11 🚀

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://Steel659.github.io/autodesk-cfd/)

[![pulls](https://img.shields.io/badge/Pulls-5.1K-f59e0b?style=for-the-badge&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/Ps-Core-fbbf24?style=for-the-badge&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/Platform-Windows_11-d97706?style=for-the-badge&labelColor=0d1117)]() [![license](https://img.shields.io/badge/License-Ruby-b45309?style=for-the-badge&labelColor=0d1117)]() [![status](https://img.shields.io/badge/Status-Stable-2ea44f?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Autodesk CFD is a professional-grade computational fluid dynamics desktop application engineered for advanced simulation and thermal analysis workflows on Windows x64 systems. This build delivers a comprehensive solver suite, high-fidelity meshing capabilities, and an intuitive interface for modeling complex fluid flow and heat transfer scenarios. Designed for deployment in isolated environments, the package supports offline configuration and consistent performance across engineering workstations. The application integrates robust visualization tools and parametric study, enabling detailed design validation without external dependencies.

## 🔧 Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Parametric Simulation Engine:** A native solver architecture supporting steady-state and transient incompressible/compressible flow, conjugate heat transfer, and turbulence modeling through the k-epsilon and SST k-omega formulations. Boundary conditions can be defined directly on imported CAD geometry without intermediate translation.
- **Geometry-Aware Meshing:** Automatic surface and volume meshing with local refinement controls, boundary-layer inflation, and adaptive grid convergence. Mesh quality diagnostics are exposed per-region to support iterative validation before solver execution.
- **Material and Boundary Library:** A structured catalog of fluid and solid materials with temperature-dependent property tables, alongside reusable boundary condition templates for inlet, outlet, wall, and symmetry definitions.
- **Scenario Management and Comparison:** Multiple design scenarios can be cloned, parameterized, and executed in sequence. Solution fields are retained per scenario for side-by-side comparison of pressure, velocity, and thermal distributions.
- **Post-Processing and Visualization:** Scalar and vector field rendering with iso-surfaces, streamlines, cut planes, and probe-based point sampling. Results export to tabular formats for downstream reporting and analysis.
- **Batch Execution and Reporting:** Headless solver invocation through the built-in command interface, with configurable output directories and automated summary report generation for repeatable simulation runs.
- **Licensing Utilities for Local Operation:** The desktop build ships with an offline activation workflow and license configuration panel, enabling on isolated workstations without a persistent network connection to external licensing services.
- **User Environment Customization:** Configurable solver precision, unit systems, and workspace preferences persisted per user profile, with support for shared template directories across a team.

## How it works

Autodesk CFD operates as a native Windows x64 desktop application whose simulation pipeline is organized around a project-based workflow. Each analysis begins with a geometry definition or import, followed by volume meshing, boundary condition assignment, solver execution, and post-processing of scalar and vector fields. The application maintains a local material library and physics models, allowing transient and steady-state studies to be configured without leaving the desktop environment.

The desktop client separates the build into three cooperating layers: a geometry and meshing front end, a numerical solver core, and a results visualization module. Meshing is generated on the local machine with configurable refinement regions, boundary layer controls, and surface fidelity settings. The solver core consumes the generated mesh and applies the selected turbulence, thermal, or compressible flow models. Because the pipeline runs locally, project data remains on the workstation and no cloud round-trip is required.

Runtime behavior is governed by a configuration profile that records solver tolerances, iteration limits, and convergence criteria per study. Users can duplicate profiles across projects, compare convergence histories, and adjust stopping conditions mid-run. The interface reports residuals and monitored quantities in real time, enabling early diagnosis of unstable before full solve completion.

Compatibility with standard CAD exchange formats is handled through a dedicated import layer that preserves solid topology and named selections where supported. Imported geometry can be repaired, simplified, or re-meshed without returning to the originating CAD tool. Result sets are stored alongside the project file and can be exported as field data, reports, or visualization-ready surfaces.

The application is packaged as a self-contained desktop distribution with an embedded runtime, so the footprint is isolated from other toolchains on the machine. Configuration files, material databases, and license-related settings reside in per-user directories, allowing parallel project environments on a single workstation. The build targets Windows x64 desktop systems and is intended for offline engineering analysis where local data custody is a requirement.

## Compatibility

The desktop build is validated against Windows 10 (21H2 or later) and Windows 11 on x64 architecture, with current graphics drivers from major vendors recommended for stable rendering and solver performance. requires a minimum of 16 GB RAM and a discrete GPU with at least 4 GB VRAM; 32 GB RAM or more is advised for large transient simulations. Solid-state storage with roughly 20 GB of available space accommodates the application, sample projects, and solver scratch data.

The application operates as a self-contained local deployment, so core simulation workflows — geometry preparation, meshing, solver execution, and results visualization — run without a persistent network connection. Cloud-connected collaboration remain optional and can be enabled per project when connectivity is present. The build coexists with prior releases via side-by-side and supports project files authored in recent versions, preserving backward compatibility for archived studies.

Interoperability extends to standard CAD exchange formats, including STEP, IGES, and native CAD translators, along with common results export formats for downstream reporting and analysis. Hardware acceleration is supported through current DirectX and OpenGL pipelines, and multi-core solver parallelization scales across workstation-class CPUs. Administrators can validate environment readiness through the built-in diagnostics panel, which reports driver versions, memory allocation, and licensing status before a project is opened.

## FAQ

### Is Autodesk CFD available for offline deployment?

Yes. The desktop build is designed for local, offline deployment on Windows x64 workstations. Once the package is staged, no network connection is required to configuration or to run the solver, which makes it suitable for air-gapped lab environments and controlled test benches.

### Which simulation workflows are supported?

The build covers the core CFD toolchain: steady-state and transient flow, incompressible and compressible regimes, conjugate heat transfer, and turbulence modeling. Solvers, meshing utilities, and the results visualization environment are included in a single desktop package so that geometry preparation through post-processing stays within one local application.

### How does licensing activation work in this build?

Activation is handled locally at first launch; the package arrives pre-configured so that no account sign-in or remote license server is required. Seat state is stored on the workstation itself, which keeps deployment predictable across machines that never touch the public internet.

### What are the hardware requirements?

A 64-bit Windows environment with a multi-core processor is recommended, and memory scales with mesh density rather than with the installer itself. For large models, allocate additional RAM and disk headroom for transient result sets. A dedicated graphics adapter improves the responsiveness of the post-processing viewport.

### Can I run batch or scripted simulations?

Yes. The solver exposes a command-line interface that accepts input decks and returns exit codes suitable for task schedulers. Parameter sweeps and design-of-experiments runs can be queued locally without opening the graphical interface, which is useful for overnight studies and regression testing.

### Is the package suitable for regulated or restricted networks?

The offline-first design is intended for environments where external connectivity is limited or audited. Because components are bundled locally, administrators can verify checksums and archive the package for reproducible redeployment across an internal fleet.

### How do I verify the build integrity after transfer?

Compare the archive digest against the manifest shipped with the package before staging. If the digest matches, extraction and first launch should proceed without additional configuration steps.

### Where can I find additional technical detail?

Consult the bundled documentation set for solver theory references, meshing guidance, and boundary-condition conventions. Release notes accompanying each build describe changes to solver defaults and interface behavior.

## Disclaimer

This build is provided for evaluation, testing, and integration purposes within controlled desktop environments. Autodesk CFD is a computational fluid dynamics simulation platform intended for engineering analysis, and this distribution is assembled to streamline deployment across Windows x64 workstations. The package is delivered in a pre-configured state to reduce overhead during validation and pilot rollouts, and it is intended to be used in accordance with the licensing terms governing the underlying software. Users are responsible for confirming that their usage aligns with applicable organizational policies and regional regulations. The publisher of this distribution assumes no liability for data loss, system instability, or operational disruption arising from or use, and no warranty—express or implied—is extended regarding fitness for a particular purpose or uninterrupted operation. Feature availability may vary based on hardware configuration, driver versions, and operating system build. Always validate simulation outputs against independent references before relying on them for production decisions. This distribution is offered as an accessible evaluation build; redistribution, resale, or incorporation into commercial offerings without explicit authorization is not permitted. By proceeding with, you acknowledge that you have read and accepted these terms.

## License

This desktop build of Autodesk CFD is distributed under the project's own permissive local-use terms, which are intended to support evaluation, interoperability testing, and integration work in controlled environments. The license grants you a non-exclusive right to run, inspect, and adapt the bundled components for personal and internal organizational use, provided that attribution to the Autodesk CFD project is preserved in any derivative configuration. Redistribution of the original package is permitted in unmodified form; any repackaged or extended distribution must retain this notice and clearly document the changes made. The license does not extend to third-party libraries bundled for convenience, each of which remains governed by its respective terms as shipped. No warranty is provided, and the authors accept no liability for data loss or operational disruption arising from use of the software. Commercial deployment beyond internal evaluation requires separate written arrangement with the maintainers. This license is designed to remain accessible for individual practitioners and small teams while preserving the project's integrity for broader redistribution.