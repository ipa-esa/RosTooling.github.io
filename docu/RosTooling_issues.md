# Known issues

This page lists what does not work as you might expect. Entries marked *fixed* stay for a while so that people who read older material find them.

## Languages and validation

**Interfaces of other nodes (fixed in 3.6.0).** A system node that lists an interface that its own package model does not declare is now an error.

**Ports with the same name (fixed in 3.3.1).** Connections used to need unique interface names. Write the interface as `<node>::<interface>`, or `<subsystem>::<node>::<interface>`, to tell two ports of the same name apart. The short form still works where the name is unique. See [Systems](RosSystemModelDescription.md).

**Connections into subsystems (fixed in 3.5.0).** Subsystem interfaces are resolved by their qualified path, and the launch file remaps the topics of connections that cross a subsystem boundary.

## Code generation

**Generated nodes have no start-up hook.** A node that has to do something when it starts, for example create a timer, has to do it in the code of the generated wrappers that you own. There is no model element for it yet.

**`ros2 launch` and nodes that read the keyboard.** A node such as `turtle_teleop_key` needs a terminal and does not work when started from a launch file. Start it with `ros2 run` in its own terminal.

**`qos:` without `durability`.** A custom `qos:` block without `durability` generates `transient_local`, so such a subscriber receives nothing from a volatile publisher. The validator warns; always write `durability:`.

**Renamed interfaces without a connection.** An interface that is renamed in a `.rossystem` is remapped only when a connection uses it. In a system that is split across hosts, name the interface in the `.ros2` model after the topic that the other host uses, or connect it.

**`launchArguments:` are fixed.** Their values cannot be overridden from the command line of the including launch file.

**Regenerating `package.xml`.** Regenerating a system adds missing dependencies to an existing `package.xml` but does not remove old ones. Delete the file to generate it again.

## Other limits

- A message field named `e` does not parse. Rename the field.
- A subsystem that is included twice through different parents passes validation.
- `tf2` listeners and broadcasters cannot be modelled. Model `/tf` and `/tf_static` as topics.
- ROS 2 Foxy is not supported. The generated `CMakeLists.txt` of a system needs CMake 3.20.

## Plugins (Preview)

The plugin interface may change in a minor release, see [Plugin concepts](PluginConcepts.md). A JAR without plugin metadata is listed as `Cannot load: no plugin metadata` and is never loaded. A plugin that you enable in the settings file takes effect only after the window is restarted, and a model with a block of a disabled plugin is generated without a hint.

## Components

See [Messages, services and actions](NewCommunicationObjects.md) for the types that the generators support.

## VS Code

**After updating the extension**, restart VS Code and every agent session that uses the RosTooling MCP server. A diagram server of the previous version that still listens on port 5008, for example one that an agent started, is reused without a version check. Stop that process and reload the window.

**Diagrams with subsystems.** Collapsed subsystem frames hide the connections between them, and the connections of a subsystem are not drawn in the diagram of its parent.

**Import Subsystem.** Searching in this tab of the catalogue updates the counter but may leave the list unfiltered. Scroll to the entry.

Problems with the extension, such as a missing Java, are in the [troubleshooting section](../vscode/reference.md) of the extension reference.

## Eclipse

See [Eclipse known issues](eclipse_issues.md).
