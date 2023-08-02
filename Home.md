### Concept

A plugin that makes it simple to export an entire assets library (icons, illustrations, etc) from Figma to a Github repository.

![Asset Settings](https://github.com/knok-healthcare/figma-assets-to-github-plugin/assets/24235108/4f62b241-5d2f-45c4-b313-6db26b152e5c)

---

### Motivation

When working with a library of assets that is rapidly growing, exporting assets starts consuming a reasonable amount of time. Consider this simple example: 
 - The "close" icon (usually represented by an X) can:
   - Be represented in multiple sizes: 16px, 20px, 24px and 32px.
   - Be drawn in multiple "styles": Filled, Outlined, etc.
   - Have different colors based on where it is used.
   - Have different variations based on the language of the country where the icon is being seen ("left-to-right" and "right-to-left")

This simple "close" icon can quickly scale to **more than 20 variations**, each one needing to be exported manually.

This plugin aims to ease this process - allowing teams to export all icons and their variations directly from Figma to a Github repository. The exported icons will be grouped by their variations so that whenever we want to use, for example, the "Close" icon we can do it as follows: `<CloseIcon :size="24" :type="Filled" />` and the correct variation will be rendered in its place.

---

**Next Chapters**

1. [Getting Started](https://github.com/knok-healthcare/figma-assets-to-github-plugin/wiki/Getting-Started)
2. [Using the plugin](https://github.com/knok-healthcare/figma-assets-to-github-plugin/wiki/Using-the-plugin)

---

<div align="center">

![Plugin icon 64x64px](https://github.com/knok-healthcare/figma-assets-to-github-plugin/assets/24235108/b858416c-cad1-49ac-aad6-b002342b8389)

</div>