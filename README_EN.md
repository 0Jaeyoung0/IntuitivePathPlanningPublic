# Intuitive Path Planning

> ⚠️ **Notice**: This project is the result of an industry-academic cooperation with **Volvo Korea**.
> Please note that due to technology transfer agreements and security regulations, the **full source code cannot be disclosed publicly**.

**Intuitive Path Planning** is a path planning application that intuitively displays the movement paths and working areas of unmanned equipment on a high-precision map, and outputs this information as high-precision UTM coordinates. Users can easily and efficiently perform path and area planning tasks simply by setting WayPoints on the screen.

<p align="center">
  <img src="./image/1.png">
  <img src="./image/2.png">
</p>

## 🚀 Features

- **Map Visualization**: Supports various image file formats (JPG, PNG, TIFF, etc.) and world files for georeferencing (jgw, pgw, tfw, etc.).
- **Diverse Path Planning**: Generation and modification of straight paths, curved paths, and paths with direction and curvature constraints tailored for unmanned equipment driving.
- **Flexible Workspace Setup**: Creation and modification of various types of working areas, including rectangular, polygonal, and free-form areas.
- **Advanced Add-ons**: Features for setting workspace margins and checking coordinate-based inside/outside inclusion.
- **Equidistant Coordinate Extraction & Export**: Accurately extracts points (equidistant interpolation) at user-defined distance intervals along the generated **paths, working areas, and margin areas** based on WayPoints. The data is exported in high-precision coordinate systems (UTM coordinates and origin-based relative coordinates), ready for immediate use in unmanned equipment operation.
  - **Output Data Format**: Includes essential elements for unmanned equipment control such as `(x, y, z)` coordinates, driving `speed`, movement `direction`, and path `curvature`.
- **Intuitive User Interface (UI)**: Provides a user-friendly GUI environment based on Qt6.

## 🛠 Tech Stack

- **Language**: C++ 17+
- **Framework**: Qt6
- **Graphics API**: OpenGL 3.3
- **Linear Algebra / Math Library**: Eigen3
- **Build System**: CMake 3.16+
