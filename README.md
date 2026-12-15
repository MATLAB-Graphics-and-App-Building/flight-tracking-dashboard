# Creating a Flight Tracking Dashboard

[![View Creating a Flight Tracking Dashboard on File Exchange](readme/matlab-file-exchange.svg)](https://www.mathworks.com/matlabcentral/fileexchange/184026-flight-tracking-dashboard)
[![Open in MATLAB Online](readme/open-in-matlab-online.svg)](https://matlab.mathworks.com/open/github/v1?repo=MATLAB-Graphics-and-App-Building/flight-tracking-dashboard&project=matlab.toml&file=tbx/flightTracker/FlightDashboardApp.mlapp&focus=true)
[![Flight Tracking Dashboard Actions](https://github.com/MATLAB-Graphics-and-App-Building/flight-tracking-dashboard/actions/workflows/flightTracker-ci.yml/badge.svg)](https://github.com/MATLAB-Graphics-and-App-Building/flight-tracking-dashboard/actions/workflows/flightTracker-ci.yml)

This repository contains the MATLAB® code for the series of articles on [_Creating a Flight Tracking Dashboard_](https://blogs.mathworks.com/graphics-and-apps/2024/02/08/creating-a-flight-tracking-dashboard-part-1-visualizing-an-aircraft/), available under the [MATLAB Graphics and App Building](https://blogs.mathworks.com/graphics-and-apps/) blog.

MATLAB provides a large suite of visualization functions tailored to scientific and engineering applications. 
In addition, MATLAB enables you to develop domain-specific visualizations. 
These can be embedded in all data analytics workflows, ranging from small-scale 
interactive [tasks](https://www.mathworks.com/help/releases/R2025b/matlab/develop-live-editor-tasks.html)
to more complex [reports](https://www.mathworks.com/products/matlab-report-generator.html), 
[apps](https://www.mathworks.com/products/matlab/app-designer.html) and 
[web apps](https://www.mathworks.com/products/matlab-web-app-server.html) 
such as dashboard-like front ends.

![](readme/FlightDashboard.png)

## Installation and Getting Started

The examples are provided as a [MATLAB toolbox](https://www.mathworks.com/help/matlab/matlab_prog/create-and-share-custom-matlab-toolboxes.html).

1. Download the latest toolbox file ([`Flight_Tracking_Dashboard.mltbx`](https://github.com/MATLAB-Graphics-and-App-Building/flight-tracking-dashboard/releases/latest/download/Flight_Tracking_Dashboard.mltbx)), or an earlier version from the [Releases](https://github.com/MATLAB-Graphics-and-App-Building/flight-tracking-dashboard/releases) section on GitHub.
2. Double-click on the toolbox installer (the `Flight_Tracking_Dashboard.mltbx` file) to install the toolbox.
3. Verify the toolbox installation by entering `>> ver flightTracker` at the MATLAB command line.
4. Launch the application by entering `>> FlightDashboardApp` at the MATLAB command line.

## [MathWorks](https://www.mathworks.com) Product Requirements

The installed toolbox requires MATLAB R2025b or a later release.
- [MATLAB&reg;](https://www.mathworks.com/products/matlab.html)
- [Aerospace Toolbox&trade;](https://www.mathworks.com/products/aerospace-toolbox.html)
- [Mapping Toolbox&trade;](https://www.mathworks.com/products/mapping.html)

### Required Add-Ons
- [GUI Layout Toolbox](https://www.mathworks.com/matlabcentral/fileexchange/47982-gui-layout-toolbox)

### Working with the Source Project

Opening the TOML project and running builds requires MATLAB R2026b or a later release.
From the repository root, enter `>> openProject("matlab.toml")` to open the project.
GUI Layout Toolbox is declared as a dependency in `matlab.toml`.

## License
The license is available in the [LICENSE.txt](LICENSE.txt) file in this GitHub repository.

Copyright 2024-2026 The MathWorks, Inc.

## Community Support
[MATLAB Central](https://www.mathworks.com/matlabcentral)
