# CoopSDK

**CoopSDK** is a free-to-use Software Development Kit (SDK) built for **Squad** modders and content creators. It provides a shared library of reusable Unreal Engine blueprints, tools, and templates designed to speed up mod development and encourage collaboration across the Squad modding community.

## Features

* **Reusable Blueprints:** Ready-to-use Unreal Engine blueprints tailored for Squad modding workflows.
* **Plug-and-Play Modularity:** Designed to integrate cleanly into existing Squad SDK projects without breaking core game dependencies.
* **Community Sharing:** Built to make it easy for creators to share, adapt, and build upon each other's work.
* **Completely Free:** Open for any Squad modder to use in their projects.

## Getting Started

### Prerequisites
* A working installation of the **Squad SDK** (via the Epic Games Launcher).
* Basic familiarity with Unreal Engine Blueprints and Squad mod packaging.

### Installation
1. Clone or download this repository:
   ```bash
   git clone https://github.com
   ```
2. Copy the `CoopSDK` folder into your Squad SDK project's `Plugins` or `Mods` directory:
   ```text
   <SquadSDK_Install_Path>/Squad/Plugins/CoopSDK
   ```
3. Launch the **Squad SDK** and verify that **CoopSDK** is enabled in **Edit > Plugins**.
4. Browse the `CoopSDK` content folder in the Content Browser to access the available blueprints and assets.

## Usage

1. Locate the blueprint or template you need inside the `CoopSDK` content folder.
2. Drag and drop actors into your level, or create child blueprints from the provided base classes to customize behavior for your mod.
3. Refer to the comments inside each blueprint graph for setup notes and exposed variables.

## Contributing

Contributions from the Squad modding community are welcome! If you have a useful blueprint, macro library, or tool you would like to share:

1. Fork this repository.
2. Create a new branch for your addition (`git checkout -b feature/your-blueprint-name`).
3. Ensure all assets are properly named, organized, and free of missing references.
4. Submit a **Pull Request** with a brief description of what your blueprint does and how to use it.

## License

This project is licensed under the **[MIT License](LICENSE)** — you are free to use, modify, and distribute these blueprints in your Squad mods. *(Be sure to add a `LICENSE` file to your repository).*

## Disclaimer

CoopSDK is a community-created resource and is not officially affiliated with or endorsed by Offworld Industries.

