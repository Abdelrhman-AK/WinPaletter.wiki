## WinPaletter WallStudio

### It is a feature that generates a whole WinPaletter theme from an image from your choice.

Elevate your desktop experience by personalizing it with a theme based on your most cherished image.  Using your wallpaper - whether a photo, art, or favorite image - WallStudio analyzes the image and extracts colors form it to create a full Windows theme. 
  
How do you do it? 
- Choose your image - simply choose a wallpaper or an image that inspires you 
- Preview your colors - see how WallStudio interprets the tones in your selected image 
- Let WallStudio create your new desktop style automatically

Entirely Offline - Everything happens on your machine. WallStudio does not use the internet or rely on cloud services, or AI for everything it uses is on your machine. Everything runs quickly, efficiently, and under your control. 
 
With WallStudio, your wallpaper is more than your desktop's background - it's the foundation for how your desktop will look and feel.

## 1. Starting

- Press on this button in main form

![MainFormButton](Assets/WallStudio/MainFormButton.png)

- You will find these two options:

![ThemeBase](Assets/WallStudio/ThemeBase.png)

- Start from scratch is recommended; the generated theme will be manipulated from a base that is the default Windows theme.
- Start will current theme; it will take the current theme as a base, but you might need to adjust the theme before starting for variant shades (if you need so).

- Click on `Next →`

## 2. Preferences

![Preferences](Assets/WallStudio/Preferences.png)

- You can choose either an image, current wallpaper or the default Windows Wallaper.
- There are advanced options to tune the generated palette.
	- Change lock screen image, and there is an option to include its colors in the generated palette
	- You can also choose either an image, current wallpaper or the default Windows Wallaper.
	
	![LockScreen](Assets/WallStudio/LockScreen.png)

	- You can rely on a single accent color if the image has multiple colors varieties and you want WallStudio to base all accent colors on the most dominant color from your image. It's a harmonious, minimalist look. Leave it unchecked for a full palette of complementary colors for a richer, more varied theme.

	![SingleAccent](Assets/WallStudio/SingleAccent.png)

	- You can change how WallStudio generates a palette. WinPaletter WallStudio can use another method for nearing the palette generated to the base theme (in case you do not like current colors nearing.)

	![AltNearing](Assets/WallStudio/AltNearing.png)

- Finally, click on `Next →` and wait until WallStudio generates the palette.

## 3. Generated Palette

- It is a preview only for the generated palette

![GeneratedPalette](Assets/WallStudio/GeneratedPalette.png)

## 4. Preview

- It will show you an approximate preview to how the generated palette is neared and applied to base theme.

![Preview](Assets/WallStudio/Preview0.png) ![Preview](Assets/WallStudio/Preview1.png) ![Preview](Assets/WallStudio/Preview2.png) ![Preview](Assets/WallStudio/Preview3.png)

## 5. Effects (Optional)

- You can manipulate the generated palette by various effects.
- It is an optional option, you will see it here and in [Palette Generator](https://github.com/Abdelrhman-AK/WinPaletter/wiki/Palette-generator)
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

1. Enable the toggle

![EffectsChecked](Assets/WallStudio/EffectsChecked.png)

2. Enable an effect, or multiple effects at the same time.
   - This is an example of some effect and how it did manipulate the generated palette
    
	  | No effect | Hot effect | Cool effect | Both hot and cool effects |
	  | --------- | ---------- | ----------- | ------------------------- |
	  | ![Effect_No](Assets/WallStudio/Effect_No.png) | ![Hot](Assets/WallStudio/Effect_Hot.png) | ![Cool](Assets/WallStudio/Effect_Cool.png) | ![Both](Assets/WallStudio/Effect_HotCool.png) |
   - In case you want to uncheck all effect and start from init, press on `Uncheck all effects` button.

3. Click on `Next →`

## 6. Revision

- Check\Uncheck what you want to apply\dismiss for the generated aspects, to avoid accidental actions
- Click on `Next →`

![Review](Assets/WallStudio/Review.png)

## 7. Finalizing

![Finalizing](Assets/WallStudio/Finalizing.png)

- Check "Load this theme and apply it" for instant application when you click on `Finish →`
- Check "Only load this theme" if you want to tune more colors when WallStudio closes, by opening aspects and continue modifications.
- Check "Save this theme as a file" if you want just to save the file and open the theme later.
- Finally, click on `Finish →` to do the choosen action.

> [!IMPORTANT]
> After finishing, you may need to readjust the theme to improve appearance and accessibility.