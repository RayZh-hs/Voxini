# Voxini Editor

Voxini Editor is a standalone application that provides a user-friendly interface for creating and editing Voxini graphs. It is written in QT + Cpp and is designed to be fast and modern.

Voxini Editor mirrors Houdini in design. The default layout consists of a tool shelf at the top, a viewport on the left and the edit panel on the right. The edit panel is split into two tabs: the graph editor at the bottom and the parameter editor / spreadsheet / code editor at the top. What is displayed depends on the context of the selected node.

Unlike Houdini, which provides rich environments, Voxini Editor focuses on providing Geometry environments, where users export geometry data to be used in Minecraft. A geometry node can be saved as a `.vda` file, for Voxini Digital Asset. It is in essence a function that takes in parameters like position, block type etc. and produces block sequences. This file can be directly used in Minecraft with Voxini Bridge, or it can be exported as schematics, which can also be injected via the bridge.
