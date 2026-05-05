## Flarum RTL support

![](https://img.shields.io/packagist/v/irmmr/flarum-ext-rtl.svg)  ![](https://img.shields.io/packagist/dt/irmmr/flarum-ext-rtl.svg)

![](https://i.postimg.cc/0yfcq73t/Screenshot-2024-11-18-at-12-38-50-Flarum-Community.png)

This extension adds right‑to‑left (RTL) support to Flarum. Unlike earlier approaches, it does not require writing additional LESS or CSS. Instead, it integrates with the existing asset pipeline and automatically generates RTL versions of compiled styles. With a simple installation, forums can support **Arabic**, **Hebrew**, **Persian**, and other RTL languages while preserving layout consistency and visual quality.

### Features

- Automatic RTL CSS generation
- Language-based RTL activation
- Custom asset mapping rules
- Payload RTL processing
- Selectable RTL driver
- Optional CSS minification

### Based on language

RTL mode can be enabled automatically based on the forum language. When a user selects an RTL language, the extension loads the corresponding RTL CSS files. This ensures that the forum layout and styling adapt dynamically without requiring manual configuration, allowing seamless switching between LTR and RTL languages.

### Install

Installation is like all flarum extensions.

```
composer require irmmr/flarum-ext-rtl
```

You can also use the latest changes.

```
composer require irmmr/flarum-ext-rtl:dev-main
```

### Update

```
composer update irmmr/flarum-ext-rtl
```

---

### Potential errors in v1.x

This extension automatically compiles your CSS to create an RTL version using the https://github.com/irmmr/rtl-css library. Users should note that the https://github.com/MyIntervals/PHP-CSS-Parser may have issues with certain new CSS properties, like `linear-gradient` and some `calc` and `color` functions, which can lead to rendering errors. To address these challenges, I have added [extra parsing methods](https://github.com/irmmr/rtl-css/tree/main/src/Parse) to https://github.com/irmmr/rtl-css, along with [encoding ](https://github.com/irmmr/rtl-css/tree/main/src/Encoder)adjustments, to help fix some of these issues. While we aim for compatibility, being aware of these limitations can assist in ensuring a smoother experience when customizing your forum’s design. The file https://github.com/irmmr/rtl-css/blob/main/bugs.json contains tests where rtlcss fails to mirror the CSS input. Out of about **150** tests, it encounters issues in **8** cases. These issues are mostly due to parsing errors from the main library https://github.com/MyIntervals/PHP-CSS-Parser. I am trying to reduce the number of these failed mirrors in the future with additional methods.


### Improvements in v2.x
Recent updates to https://github.com/MyIntervals/PHP-CSS-Parser have significantly improved parsing reliability. Following these improvements, I have also updated https://github.com/irmmr/rtl-css to better leverage the newer parser behavior and refine the internal flipping logic.

As a result, the number of known failing mirror tests has been reduced from **8 cases to only 1**. The remaining case is not strictly a bug but rather a currently unsupported feature: flipping values stored inside CSS custom properties when they are intended to act as directional aliases.

For example:
```css
/*Input:*/
:root {--pad: 10px 5px 2px 4px}

/*Expected RTL:*/
:root {--pad: 10px 4px 2px 5px}
```
Handling this correctly would require semantic awareness that the variable represents a directional shorthand (top right bottom left). Since CSS custom properties are arbitrary and may contain any value, automatically flipping them safely is not always possible without explicit metadata or alias hints.

I am currently exploring ways to implement support for this case in rtlcss as well. While this pattern does not appear to be used in Flarum’s current styles, adding support for it could help prevent potential issues in future customizations.

Aside from this limitation, the remaining cases are now handled correctly and the mirroring accuracy has improved significantly.

---

### Directives

This extension allows users to add directives to their custom CSS for enhanced control.
For example, using `/* rtl:ignore */` lets the extension know to ignore specific CSS rules, ensuring they remain unaffected by RTL adjustments. 

[https://github.com/irmmr/rtl-css#directives](https://github.com/irmmr/rtl-css#directives)

### Asset Mapping Rules, Payloads, and Drivers

The extension provides advanced flexibility for developers and forum administrators who need fine‑grained control over asset handling and RTL compilation behavior.

#### 💡 Asset Mapping Rules
This feature lets you define custom mapping patterns for assets such as CSS, JS, and payload resources.  
You can match asset paths (local or external) and redirect or rewrite them dynamically.

For example:
- Replace or mirror asset URLs ending in `.css` with their `.rtl.css` equivalents.
- Handle resources hosted on CDNs or third‑party domains using custom mapping rules.

This makes it possible to manage non‑local assets or apply unconventional RTL compilation strategies while maintaining predictable behavior.

#### 📦 Payloads
Payload rules allow targeting specific Flarum payload keys for RTL processing.  
If the payload contains style or layout‑related bundles, the extension attempts to generate RTL equivalents automatically.

This ensures consistent styling for dynamic or extension‑supplied payloads without manual intervention.

#### ⚙️ Drivers
The driver system determines **how RTL assets are generated**:
- **rtlcss** — the main compiler; generates true RTL versions of CSS automatically.  
- **custom** — disables automatic compilation, letting Asset Mapping Rules fully control your RTL asset management workflow.

By combining these three components — **Drivers**, **Mapping Rules**, and **Payloads** — the extension offers flexible control over every stage of the RTL asset pipeline.  
You can choose between automated compilation or fine‑tuned manual mapping, depending on your customization goals.


## Links

- [Packagist](https://packagist.org/packages/irmmr/flarum-ext-rtl)
- [Github](https://github.com/irmmr/flarum-ext-rtl)
- [RTLCss](https://github.com/irmmr/rtl-css)
