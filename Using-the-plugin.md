## Plugin settings

### Export format

Currently the plugin supports exporting assets directly as "SVG" or "Vue Components".
- **Exporting icons as SVG**: Icons won't be grouped and will be exported as individual files.
- **Exporting icons as Vue Components:** Icons are grouped by name and allow to specify a secondary Figma board with RTL variants

### Github config

![Github tab](https://github.com/knok-healthcare/figma-assets-to-github-plugin/assets/24235108/66bae75e-b086-4c68-bf09-87862ad49aa0) 

- **Repository owner:** The username of the Github account that "owns" the repository. (This can be a personal account or organization)
- **Repository name:** The Github repository that will receive the assets
- **Base branch:** The branch that will be targeted by the Pull Request created by the plugin
- **Destination folder:** The folder inside the repository that should contain the exported assets
- **Github Personal Access Token:** A token with write access to the specified repository. ([How to create a PAT](https://github.com/knok-healthcare/figma-assets-to-github-plugin/wiki/Getting-Started#creating-a-personal-access-token))
  - ⚠️ The plugin **only** uses this token to call the Github API.

---

## Export process

After defining how you want the assets to be exported and the Github repository details:
- Click the "Export" button
- Wait for the loading screen to disappear and the success message to show up:

![Loading Screen](https://github.com/knok-healthcare/figma-assets-to-github-plugin/assets/24235108/f2d561f5-84d0-49ab-ae27-0e72136fbba1)
![Success message](https://github.com/knok-healthcare/figma-assets-to-github-plugin/assets/24235108/b9e611d7-4114-4e21-a823-76405a7fd667)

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
