Prawn consists of a mixture of stable, well-supported features and more experimental features that are likely to change over time. We are going to spend a good amount of effort throughout our 1.x release line stabilizing things, but this document should give you an idea of what to expect when upgrading Prawn to newer versions.

In addition to the information on this page, you should check out [Prawn's API documentation](http://prawnpdf.org/api-docs/) for a feature-by-feature reference, and also look at the [Prawn manual](http://prawnpdf.org/manual.pdf) for usage instructions.

#### Levels of backwards-compatibility support

Prawn's version numbers consist of the usual version format, i.e. MAJOR.MINOR.TINY.

* **Stable API** features will only break compatibility when the MAJOR version changes.
* **Extension API** features can break compatibility on MINOR releases, but deprecation warnings will be displayed in an official stable release for at least 30 days before a change is made.
* **Experimental API** features can break compatibility on any MINOR release, without advanced notice.
* **Prawn Internals** are subject to change at any time, even in TINY releases. Do not depend on them. Any features not included in our API documentation should be considered internals. 

#### Recommendations

If you are writing a Prawn extension, it's recommended to stick to the Stable + Extension APIs.

If you are writing a Prawn application, it's recommended to stick to Stable APIs only if you do not want to actively read release notes and possibly change your code on each MINOR update.

Using experimental APIs is encouraged for testers and folks working on projects they don't mind updating when new stuff breaks old code.

#### Compatibility matrix

Below is a list of all namespaces with public functionality in Prawn, based on the level of APIs 
they support (as of Prawn 0.15):

| Namespace                | Stable API | Extension API     | Experimental API |
| ------------------------ |------------| ----------------- | ---------------- |
| [Document]               | YES        | YES               | YES              |
| [Graphics]               | YES        | -                 | -                |
| [Graphics::CapStyle]     | YES        | -                 | -                |
| [Graphics::Color]        | YES        | -                 | -                |
| [Graphics::Dash]         | YES        | -                 | -                |
| [Graphics::JoinStyle]    | YES        | -                 | -                |
| [Graphics::Patterns]     | YES        | -                 | -                |
| [Graphics::Transformation] | YES      | -                 | -                | 
| [Graphics::Transparency] | YES        | -                 | -                |
| [Images]                 | YES        | -                 | -                |
| [Measurements]           | YES        | -                 | -                |
| [Outline]                | YES        | -                 | -                |
| [SoftMask]               | YES        | -                 | -                |
| [Stamp]                  | YES        | -                 | -                |
| [Text]                   | YES        | -                 | -                |
| [BoundingBox]            |            | YES               | -                |
| [Images::Image]          | -          | YES               | -                |
| [Images::JPG]            | -          | YES               | -                |
| [Images::PNG]            | -          | YES               | -                |
| [ImageHandler]           | -          | YES               | -                |
| [::Prawn]                | -          | YES               | -                |
| [Text::Formatted::Box]   | -          | YES               | YES              |
| [Text::Formatted::Parser]| -          | YES               | -                |
| [Document::ColumnBox]    | -          | -                 | YES              |
| [Document::Security]     | -          | -                 | YES              |
| [Font]                   | -          | -                 | YES              |
| [::Numeric]              | -          | -                 | YES              |
| [Repeater]               | -          | -                 | YES              |
| [Table]                  | -          | -                 | YES              |
| [Table::Cells]           | -          | -                 | YES              |
| [Table::Cell]            | -          | -                 | YES              |
| [Text::Box]              | -          | -                 | YES              |
| [Text::Formatted]        | -          | -                 | YES              |

[BoundingBox]: http://prawnpdf.org/api-docs/Prawn/Document/BoundingBox.html
[Text::Formatted::Box]: http://prawnpdf.org/api-docs/Prawn/Text/Formatted/Box.html
[Text::Box]: http://prawnpdf.org/api-docs/Prawn/Text/Box.html
[Graphics::CapStyle]: http://prawnpdf.org/api-docs/Prawn/Graphics/CapStyle.html
[Graphics::Dash]:  http://prawnpdf.org/api-docs/Prawn/Graphics/Dash.html
[Table::Cells]: http://prawnpdf.org/api-docs/Prawn/Table/Cells.html
[Graphics::Color]: http://prawnpdf.org/api-docs/Prawn/Graphics/Color.html
[Document::ColumnBox]: http://prawnpdf.org/api-docs/Prawn/Document/ColumnBox.html
[Document]: http://prawnpdf.org/api-docs/Prawn/Document.html
[Text::Formatted]: http://prawnpdf.org/api-docs/Prawn/Text/Formatted.html
[Font]: http://prawnpdf.org/api-docs/Prawn/Font.html
[Graphics]: http://prawnpdf.org/api-docs/Prawn/Graphics.html
[Images::Image]: http://prawnpdf.org/api-docs/Prawn/Images/Image.html
[Images::JPG]: http://prawnpdf.org/api-docs/Prawn/Images/JPG.html
[Images::PNG]: http://prawnpdf.org/api-docs/Prawn/Images/PNG.html
[ImageHandler]: http://prawnpdf.org/api-docs/Prawn/ImageHandler.html
[Images]: http://prawnpdf.org/api-docs/Prawn/Images.html
[Graphics::JoinStyle]: http://prawnpdf.org/api-docs/Prawn/Graphics/JoinStyle.html
[Measurements]: http://prawnpdf.org/api-docs/Prawn/Measurements.html
[::Numeric]: http://prawnpdf.org/api-docs/Numeric.html
[Text::Formatted::Parser]: http://prawnpdf.org/api-docs/Prawn/Text/Formatted/Parser.html
[Graphics::Patterns]: http://prawnpdf.org/api-docs/Prawn/Graphics/Patterns.html
[::Prawn]: http://prawnpdf.org/api-docs/Prawn.html
[Repeater]: http://prawnpdf.org/api-docs/Prawn/Repeater.html
[Document::Security]: http://prawnpdf.org/api-docs/Prawn/Document/Security.html
[SoftMask]: http://prawnpdf.org/api-docs/Prawn/SoftMask.html
[Stamp]: http://prawnpdf.org/api-docs/Prawn/Stamp.html
[Table]: http://prawnpdf.org/api-docs/Prawn/Table.html
[Text]: http://prawnpdf.org/api-docs/Prawn/Text.html
[Graphics::Transformation]: http://prawnpdf.org/api-docs/Prawn/Graphics/Transformation.html
[Graphics::Transparency]: http://prawnpdf.org/api-docs/Prawn/Graphics/Transparency.html
[Outline]: http://prawnpdf.org/api-docs/Prawn/Outline.html
[Table::Cell]:  http://prawnpdf.org/api-docs/Prawn/Table/Cell.html