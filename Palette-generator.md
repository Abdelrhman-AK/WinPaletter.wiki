## WinPaletter Palette Generator got updated in the new version `1.0.9.8`, with better methods and effects!

## Index
1. [Palette generator with versions `1.0.9.8+`](#Palette-generator-with-versions-`1.0.9.8+`)
2. [Palette generator for older versions `obsolete`](#Palette-generator-for-older-versions-`obsolete`)

## Introduction

If you're unsure about which colors to use for your Windows theme, WinPaletter can help by generating a color palette from a color\s, from an image or by using your current palette.

---

# Palette generator with versions `1.0.9.8+`

## Differences between `1.0.9.8+` and older versions

| Point | `1.0.9.8+` | `Older versions` |
| ----- | ---------- | ---------------- |
| **Method of applying (distribution) of the generated a palette** | Approximating with the palette used in the open aspect | Random distribution |
| **Colors number used for palette generation if its mode is checked** | You can input one or more | One only, with an option with a second color that is first color inversion |
| **Manipulating the palette by various visual effects** | ✅ | ❌ |
| **Have history list for random palette generations** | ❌ | ✅ (So that you can review random generations) |
| **Controlling maximum colors, quality and brightness of the generated palette** | ❌ (As the generated palette is approximated to the palette used in the open aspect, so there is no need to this feature) | ✅ |

## Colors effects

- You can manipulate current palette or generated palette by various effects.
- It is an optional option, you will see it here and in [WallStudio](https://github.com/Abdelrhman-AK/WinPaletter/wiki/WallStudio) (complete theme generator from an image)
- This is a list of effects used, with their explanation:

| Effect | Explanation |
| ------ | ----------- |
| **macOS Semantic** | Applies macOS Semantic palette quantization |
| **Material Design Expressive 3** | Applies Android Material Design Expressive 3 (2025) palette quantization |
| **Material Design** | Applies Android Material Design palette quantization |
| **2016** | Applies a vintage 2016-style photo filter |
| **Metro** | Applies Metro UI palette quantization |
| **Frutiger Aero** | Applies Frutiger Aero palette quantization |
| **256 Colors** | Reduces palette to 256-color palette |
| **Web Safe** | Maps palette to nearest web-safe color |
| **Monochrome** | Pure black and white without gradients |
| **Posterize** | Reduces color palette for stylized look |
| **Hard Light** | Strong, high-contrast blending simulation |
| **Soft Light** | Applies a soft-light blending simulation |
| **Vibrance** | Enhances muted colors without oversaturating vivid ones |
| **Highlight Tint** | Colorizes bright areas selectively |
| **Shadow Tint** | Colorizes dark areas selectively |
| **Blend** | Blends palette colors with a specified color |
| **Glow Boost** | Brighter and more luminous highlights |
| **X-Ray** | Cool bluish glow with inverted details |
| **Infrared** | Red-green inversion for infrared look |
| **Thermal Vision** | Maps brightness to heat colors (blue→red→white) |
| **Underwater** | Applies blue-green filter and reduced contrast |
| **Fog (Haze)** | Simulates fog by blending with white |
| **Matte** | Flat, soft contrast for cinematic matte tone |
| **Faded** | Faded look by lowering contrast |
| **Pop Art** | Vivid colors and extreme contrast |
| **Pastel** | Soft, light, and low contrast tones |
| **Noir** | High contrast black and white look |
| **Vintage (Retro)** | Sepia blend with faded contrast |
| **Filmic (Cinematic Tone)** | Balancing cool shadows and warm highlights for cinematic depth |
| **Night (Moonlight)** | Adds bluish desaturated moonlight tone |
| **Sunset (Golden Hour)** | Adds warm orange glow for sunset effect |
| **Hot** | Adds a warm red tint |
| **Cool** | Adds a cool blue tint |
| **Saturate** | Boosts or reduces saturation |
| **Hue Rotation** | Rotates hue angle on the color wheel |
| **Sepia** | Applies a warm brown vintage tone |
| **Grayscale** | Converts to grayscale tones |
| **Invert** | Inverts RGB channels |
| **Lighten** | Lightens the palette |
| **Darken** | Darkens the palette |
| **Brightness** | Adjusts overall brightness |
| **Reverse** | Reverses RGB order (swaps channels RGB ↔ BGR) |

## How to generate a palette

### 1. In main form, open an aspect that has colors. Aspects without colors like Sounds do not have palette generator. We will use "Classic Colors" as an example.

### 2. Adjust the colors as you want.

![Starting](Assets/PaletteGenerator/Starting.png)

### 3. Press on `Generate a palette`

![GenButton](Assets/PaletteGenerator/GenButton.png)

### 4. You will find 3 ways to generate a palette, choose one of them

![3Modes](Assets/PaletteGenerator/3Modes.png)

#### 1. Current preferences:
- The generated palette is exactly your palette in the open aspect (for current example, the palette is the open classic colors palette)
- You can manipulate it by effects (will be discussed later on)

![CurrentPreferences](Assets/PaletteGenerator/CurrentPreferences.png)

#### 2. Colors:

- Press on **`+`** button to add a color

![Colors_Add](Assets/PaletteGenerator/Colors_Add.png)

- You can right click a color to remove it.
- Click on a color to edit it.
- You can see here adding one color only created a variation of colors inside the generated palette.
- You can manipulate it by effects (will be discussed later on)

![Colors_Generated](Assets/PaletteGenerator/Colors_Generated.png)

#### 3. Image:

![Image_Generated](Assets/PaletteGenerator/Image_Generated.png)

- You can use an image from your choice, current wallpaper or the wallpaper used in current theme.
- You can manipulate it by effects (will be discussed later on)

### 5. Apply an effect to your palette (Optional)

1. Enable the toggle

![Effects_Enable](Assets/PaletteGenerator/Effects_Enable.png)

2. Enable an effect, or multiple effects at the same time.
   - This is an example of 2016-effect and how it did manipulate classic colors palette
   -  | Before | After |
	  | ------ | ----- |
	  | ![Starting](Assets/PaletteGenerator/Starting.png) | ![Effects_2016](Assets/PaletteGenerator/Effects_2016.png) |
   - In case you want to uncheck all effect and start from init, press on `Uncheck all effects` button.

	
### 6. Review your palette (Optional)
- Check `Show me the generated palette` option

![ShowPalette](Assets/PaletteGenerator/ShowPalette.png)

### 7. Finalizing

- Press `OK` if you want the generated palette
- Press `Cancel` if you do not want it and want to revert back to previous palette.

![Finalizing](Assets/PaletteGenerator/Finalizing.png)

---


# Palette generator for older WinPaletter versions `obsolete`

## 1. Generate a Palette from an Image

### 1. Click the Toolbar Button

![Toolbar Button](Assets/PaletteGenerator/Old/0.png)

### 2. Select "Generate a palette from an image"

![Generate from Image](Assets/PaletteGenerator/Old/1_0.png)

### 3. Choose Image Source

You can use your current wallpaper or pick any image from your device.

![Choose Image](Assets/PaletteGenerator/Old/2_0.png)

### 4. Adjust Options

Customize the maximum number of colors, quality, and whether to ignore white colors.

![Options](Assets/PaletteGenerator/Old/2_1.png)

### 5. Tune Color Degrees

Adjust color degrees if you need to improve accessibility with your current Windows appearance.

![Color Degrees](Assets/PaletteGenerator/Old/2_2.png)

### 6. View the Generated Palette

See the palette created from your selected image.

![Palette Result](Assets/PaletteGenerator/Old/2_3.png)

### 7. Apply the Palette

You can randomly assign the generated palette to your Windows colors, as shown below:

![Distribute Palette](Assets/PaletteGenerator/Old/2_4.png)

![Distribute Palette Example](Assets/PaletteGenerator/Old/2_6.png)

### 8. Action Buttons

![Action Buttons](Assets/PaletteGenerator/Old/2_5.png)

- **Done**: Close the window and keep the new palette.
- **Cancel**: Close the window and restore your previous palette.

---

## 2. Generate a Palette from a Color

### 1. Click the Toolbar Button

![Toolbar Button](Assets/PaletteGenerator/Old/0.png)

### 2. Select "Generate a palette from a color"

![Generate from Color](Assets/PaletteGenerator/Old/1_1.png)

### 3. Choose Your Color and Settings

Pick your base color, set the minimum number of colors, and choose whether to include inverted shades for more variety.

![Choose Color](Assets/PaletteGenerator/Old/3_0.png)

### 4. Tune Color Degrees

Adjust color degrees if you need to improve accessibility with your current Windows appearance.

![Color Degrees](Assets/PaletteGenerator/Old/3_1.png)

### 5. View the Generated Palette

See the palette created from your selected color.

![Palette Result](Assets/PaletteGenerator/Old/3_2.png)

### 6. Apply the Palette

You can randomly assign the generated palette to your Windows colors, as shown below:

![Distribute Palette](Assets/PaletteGenerator/Old/3_3.png)

![Distribute Palette Example](Assets/PaletteGenerator/Old/3_4.png)

### 7. Action Buttons

![Action Buttons](Assets/PaletteGenerator/Old/2_5.png)

- **Done**: Close the window and keep the new palette.
- **Cancel**: Close the window and restore your previous palette.