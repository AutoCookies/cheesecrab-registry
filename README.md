# Cheesecrab Plugin Registry

This is the decentralized registry for the Cheesecrab Microkernel Ecosystem.

## How to add a plugin
1. Create your own GitHub repository for the plugin.
2. Add a `manifest.json` following the CCPSP standard.
3. Open a Pull Request here to add your plugin to the `registry.json` list.

## Registry Schema
The `registry.json` file must contain:
- `id`: Unique identifier (snake_case)
- `name`: Human-readable name
- `repository`: Public Git URL
- `description`: Short summary of the plugin and its agent skills.
