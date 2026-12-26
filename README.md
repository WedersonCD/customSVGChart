# Custom SVG Chart for Qlik Sense

A Qlik Sense visualization extension that turns SVG templates into data-driven custom visual objects.

## Project goal

Give BI developers more control over how measures are displayed beyond standard chart types. Designers can build a visual template in SVG, define text placeholders, and bind those placeholders to Qlik measures.

## Technology stack

- JavaScript, jQuery and AMD module loading.
- Qlik Sense Extension API, property panel and hypercube layout.
- SVG markup and Qlik measure expressions.

## Technical approach

- Read the measure results from the Qlik hypercube's grand totals.
- Associate each configured measure with a placeholder in the SVG.
- Replace placeholders and render the resulting SVG when the extension paints.
- Support three input modes: a URL, raw SVG text (including expression-generated text), and bundled templates.

Only use trusted SVG markup, URLs and Qlik expressions. The accessibility of external URLs depends on the environment's security and network settings.

## Installation

Package the extension's files with the QEXT file at the ZIP root and import using the supported Qlik Sense extension installation workflow. Add **Custom SVG Chart** to a sheet.

See [CHANGELOG.MD](CHANGELOG.MD) for release details.

## SVG input modes

| Mode | Description |
| --- | --- |
| SVG Public URL | Reference an accessible SVG file, including one hosted in a Qlik content library. |
| SVG RAW TEXT | Paste the SVG markup or use an expression returning SVG text. |
| From Template folder | Select one of the bundled templates in the [SVG Template Samples](<SVG Template Samples/>) folder. |

Example content-library URLs:

- Qlik Sense Enterprise: `https://<your-sense-server>/content/<library>/<file>.svg`
- Qlik Sense Desktop: `http://localhost:4848/content/default/<file>.svg`

## Usage

1. Create an SVG containing distinct placeholder labels. Avoid special characters in the placeholder name. The example was prepared in PowerPoint.

![Example SVG with placeholder labels](<SVG Template Samples/Tutorial_Image_Hold_Place.png>)

2. If using a content-library URL, upload the SVG to an authorized Qlik content library; for Desktop, use the local default content folder.
3. Add the extension to a Qlik sheet, choose the SVG input mode, and configure the corresponding URL, markup or template.

![SVG input configuration](<SVG Template Samples/Tutorial_Image_SVG_Link.png>)

4. Add a measure and enter the matching placeholder label in the **Place Holder Value** property.

![Measure placeholder configuration](<SVG Template Samples/Tutorial_Imagem_ADD_Measure.png>)

## Samples

![Sample visualization 1](<SVG Template Samples/3_sample_image.png>)
![Sample visualization 2](<SVG Template Samples/second_sample_image.png>)
![Sample visualization 3](<SVG Template Samples/first_sample_image.png>)

## Feedback

Open a GitHub issue for bugs or feature suggestions. See [LICENSE](LICENSE) for licensing.
