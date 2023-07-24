## Configuration

### Export format

Currently the plugin supports exporting assets directly as "SVG" or "Vue Components".
- **Exporting icons as SVG**: Icons won't be grouped and will be exported as individual files.
- **Exporting icons as Vue Components:** Icons are grouped by name and allow to specify a secondary Figma board with RTL variants

### Github settings

![Github tab](https://github.com/knok-healthcare/figma-assets-to-github-plugin/assets/24235108/66bae75e-b086-4c68-bf09-87862ad49aa0) 

In the Github tab we can configure the repository that will receive the assets exported from Figma:
- **Repository owner:** The username of the Github account that "owns" the repository. (This can be a personal account or organization)
- **Repository name:** The Github repository that will receive the assets
- **Base branch:** The branch that will be targeted by the Pull Request created by the plugin
- **Destination folder:** The folder inside the repository that should contain the exported assets
- **Github Personal Access Token:** A token with write access to the specified repository. ([How to create a PAT](https://github.com/knok-healthcare/figma-assets-to-github-plugin/wiki/Getting-Started#creating-a-personal-access-token))
  - ⚠️ The plugin **only** uses this token to call the Github API.

---

Previous chapter: [Getting Started](https://github.com/knok-healthcare/figma-assets-to-github-plugin/wiki/Getting-Started)
