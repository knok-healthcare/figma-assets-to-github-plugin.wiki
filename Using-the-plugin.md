## Plugin settings

### Figma config
<img width="540" alt="Figma settings section" src="https://github.com/user-attachments/assets/b422eece-bdf2-4ce3-9c45-1e1d82b95188" />

- **Page**: The Figma page where the plugin will search for assets.
- **Assets**: A list of assets, from the selected page, that the plugin should export to code.

### Code config
<img width="536" alt="Code settings section" src="https://github.com/user-attachments/assets/5638165d-eb76-4c0e-8af6-fa5b1ed312ef" />

- **Format**: Defines in which format the assets should be exported.
  - For now, only SVG and Vue formats are supported (more formats can be added in the future)
  - When “Vue” option is selected, a list of component properties appears. This is used to specify which variants of the components should be exported to code and what should be the default value of those properties.

### Export config
<img width="545" alt="Export settings section" src="https://github.com/user-attachments/assets/046aa51b-5b57-4084-8343-d7079efaf86f" />

- **Old prefix**: A text that will be removed from the beginning of the name of every asset.
    - Example: For an asset called Icon/Plus, if we define the “Old prefix” as “Icon/”, the asset final name will be just “Plus”.
- **New prefix**: A text that will be added to the beginning of the name of every asset.
    - Example: For an asset called “Plus”, if we define the “New prefix” as “Icon/”, the asset final name will be “Icon/Plus”.
- **Old suffix**: A text that will be removed from the end of the name of every asset.
    - Example: For an asset called “PlusIcon”, if we define the “Old suffix” as “Icon”, the asset final name will be just “Plus”.
- **New suffix**: A text that will be added to the end of the name of every asset.
    - Example: For an asset called “Plus”, if we define the “New suffix” as “Icon”, the asset final name will be “PlusIcon”.

### Github config

<img width="541" alt="Github settings" src="https://github.com/user-attachments/assets/fb26c26b-987c-48f5-8848-79a258874c6e" />

- **Repository:** The name of the Github account and repository, separated by a "/".
- **Base branch:** The branch that will be targeted by the Pull Request created by the plugin.
- **Destination folder:** The folder inside the repository that should contain the exported assets.
- **Github Personal Access Token:** A token with write access to the specified repository. ([How to create a PAT](https://github.com/knok-healthcare/figma-assets-to-github-plugin/wiki/Getting-Started#creating-a-personal-access-token))
  - ⚠️ The plugin **only** uses this token to call the Github API.

---

## Export process

After defining how you want the assets to be exported and the Github repository details:
- Click the "Export" button
- Wait for the loading screen to disappear and the success message to show up
- Confirm that the pull request appears in the repository that was configured:

<img width="382" alt="Captura de ecrã 2023-08-02, às 00 48 55" src="https://github.com/knok-healthcare/figma-assets-to-github-plugin/assets/24235108/7af6ca73-427d-4df1-9020-9f16eb54db9b">

---

**Previous Chapters**

1. [Home](https://github.com/knok-healthcare/figma-assets-to-github-plugin/wiki)
2. [Getting Started](https://github.com/knok-healthcare/figma-assets-to-github-plugin/wiki/Getting-Started)

---

<div align="center">

![Plugin icon 64x64px](https://github.com/knok-healthcare/figma-assets-to-github-plugin/assets/24235108/b858416c-cad1-49ac-aad6-b002342b8389)

</div>
