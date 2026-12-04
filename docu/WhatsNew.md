# What's new in 2026

The core (RosTooling) and the VS Code extension have separate versions. Each extension release bundles one core release, so you only install the extension. The full lists are the `CHANGELOG.md` files of the two repositories.

## Overview

| Date | Core | Extension | Highlights |
| --- | --- | --- | --- |
| 2026-12-03 | 3.6.0 | 2.6.0 | [Plugins](PluginConcepts.md) (Preview), completion and hover, fixed-size arrays, `launchArguments:` |
| 2026-11-16 | 3.5.0 | 2.5.0 | Target distributions, auto-connect |
| 2026-11-13 | 3.4.0 | 2.4.0 | GLSP diagram server, MCP authoring tools |
| 2026-11-03 | 3.3.x | 2.3.0 | Qualified interface names, launch substitutions, validation before generation |
| 2026-09-16 | 3.2.x | 2.0.0 | RosTooling Studio in VS Code |

## Core 3.2 to 3.6

**Languages.** Connections in a `.rossystem` can name ports as `node::interface` and `subsystem::node::interface`, which also fixes two ports of the same name (3.3.1). Parameter values can be launch substitutions such as `$(find-pkg-share ...)` and `$(var ...)` (3.3.2), and the validator warns about a variable that is not declared (3.3.3). A package lists the `dependencies` it needs and they end up in `package.xml` (3.3.3).

**Generation.** Generation validates the model first and refuses to emit files for a model with errors (3.3.3). The new [target distribution](TargetDistributions.md) registry knows Humble, Jazzy, Kilted, Lyrical and Rolling, and the generated code follows what each one needs (3.5.0). Lifecycle nodes launch correctly on every distribution (3.5.0).

**Diagram server.** A GLSP server builds, lays out and edits the diagram of every model (3.4.0), see [Diagram server](GlspServer.md). Auto-connect proposes connections between the nodes of a system (3.5.0).

**Plugins (Preview).** Packages and systems can model pluginlib plugins, bases and slots, and a plugin interface lets JARs add `@` blocks to the models and files to the generated packages (3.6.0), see [Plugin concepts](PluginConcepts.md).

**More in 3.6.0.** Message fields can be arrays of [fixed or bounded size](NewCommunicationObjects.md#arrays). A system with `fromFile:` can have [arguments for its launch file](RosSystemModelDescription.md#arguments-of-the-launch-file). The editors complete and describe the elements inside quoted references. A system node that lists interfaces of another node, or the same interface name twice, is now an [error](Validation.md#interfaces-of-system-nodes). Fixed are, among others, `Base64` parameter values, package models in `dependencies:`, the `default:` of system parameters, the parameter files of nodes with a namespace and the forwarding of parameter changes in generated nodes. Regenerate the code to get the generator fixes; your logic files are not touched.

## Extension 2.0 to 2.6

- **2.0**: RosTooling Studio, the diagram editor for all four file types, see [RosTooling Studio](../vscode/studio.md).
- **2.3**: A new webview for the Studio, with the catalogue drawer and qualified interface names.
- **2.4**: The diagrams are built by the Java GLSP server, and the MCP server gets coordinate-free tools to author systems, packages and types, see [MCP server and agent skills](../vscode/mcp-and-agents.md).
- **2.5**: The auto-connect dialog and its MCP tool, and the choice of the ROS 2 distribution.
- **2.6**: [Plugin management](../vscode/plugins.md) (Preview), plugin editing in the Studio, the skills `ros-bt` and `ros-docker`, and the MCP tools `ros_add_interface`, `ros_batch`, `ros2_add_plugin_base` and `ros_attach_plugins`.

## Documentation

This site is built with Sphinx. It was rewritten for VS Code, and the Eclipse pages moved into legacy sections. The rossdl pages are archived because RosTooling has its own generators.

## Things that change when you update

- **The default distribution.** Without `$ROS_DISTRO`, generation targets the newest LTS distribution. It was Humble before 3.5.0, was Jazzy in 3.5.0 and is Lyrical now. Set `ROS_DISTRO` or pass the distribution to keep another one.
- **`ament_target_dependencies` is gone.** Generated build files link with `target_link_libraries(... ${pkg_TARGETS})`, because Lyrical and Rolling removed the old macro. Do not edit generated build files to bring it back.
- **Newer CMake minimums.** Packages for Kilted and later require CMake 3.20.
- **Restart after updating.** Restart VS Code and your agent sessions, see [Known issues](RosTooling_issues.md#vs-code).
- **Two new errors.** Models that list interfaces of another node, or one interface name twice for a node, were already wrong and are now reported.
- **The plugin syntax changed in the Preview.** Plugin bases, libraries and slots use the syntax of [Plugin blocks](PluginBlocks.md). Models written for an earlier development build have to be adapted.
- **Models.** `.ros`, `.ros1`, `.ros2` and `.rossystem` files of earlier releases still parse. The two new errors above are the only new ones.
