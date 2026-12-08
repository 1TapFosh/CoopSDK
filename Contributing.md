# Contributing to CoopSDK

Thank you for helping grow **CoopSDK**! To keep the repository clean, modular, and free of broken references in Unreal Engine, please follow these guidelines before submitting a Pull Request.

## Folder & Asset Naming Conventions

Follow standard Unreal Engine naming prefixes so creators can quickly identify asset types:

* **Blueprint Class:** `BP_` (e.g., `BP_SpawnManager`)
* **Blueprint Interface:** `BPI_` (e.g., `BPI_Interactable`)
* **Blueprint Function Library:** `BPFL_` (e.g., `BPFL_MathHelpers`)
* **Blueprint Macro Library:** `BPML_` (e.g., `BPML_LoopUtilities`)
* **Widget Blueprint:** `WBP_` (e.g., `WBP_CompassOverlay`)
* **Data Table:** `DT_` (e.g., `DT_LoadoutPresets`)
* **Enum / Struct:** `E_` / `F_` (e.g., `E_TeamFaction`, `F_ObjectiveData`)

### Organizing Your Files
Place new additions inside a dedicated subfolder under `CoopSDK/Content/` rather than the root directory:
```text
CoopSDK/Content/<Category>/<YourFeatureName>/
```

## Blueprint Quality Checklist

Before committing `.uasset` files, verify the following in the Squad SDK:

1. **No Broken References:** Right-click your folder in the Content Browser and select **Fix Up Redirectors in Folder**. Ensure your assets do not reference files outside of `CoopSDK` or base `Squad` content.
2. **Comment Your Graphs:** Use Comment boxes (`C` key) to explain what each section of your Blueprint does and document any exposed `Instance Editable` variables.
3. **Clean Compile:** Open every modified Blueprint and confirm it compiles with **0 errors and 0 warnings**.
4. **Test in PIE:** Verify the Blueprint works properly in Play-In-Editor (PIE) without generating runtime log errors.

## How to Submit a Contribution

1. **Fork** the repository and create a new branch (`git checkout -b add/your-feature-name`).
2. **Commit** only your new or modified `.uasset` / `.umap` files—avoid committing `Saved/`, `Intermediate/`, or `DerivedDataCache/` folders.
3. Open a **Pull Request** explaining:
   * What your Blueprint/tool does
   * How to set it up in a level or existing Blueprint
   * Which version of the Squad SDK it was tested on
