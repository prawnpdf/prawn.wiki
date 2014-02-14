* **Stable API** follows semantic versioning, and will only change when the MAJOR version changes.
* **Experimental API** can change on any MINOR release, without advanced notice.
* **Extension API** can change on MINOR releases, but deprecation warnings will be displayed for at least 30 days in most cases before a change is made.
* **Prawn Internals** are subject to change at any time, even in TINY releases. Do not depend on them. Any features not included in our API documentation should be considered internals.

If you are writing a Prawn extension, it's recommended to stick to the Stable + Extension APIs.

If you are writing a Prawn application, it's recommended to stick to Stable APIs only if you do not want to actively read release notes and possibly change your code on each MINOR update.

Using experimental APIs is encouraged for testers and folks working on projects they don't mind updating when new stuff breaks old code.



| Namespace                | Stable API | Extension API     | Experimental API |
| ------------------------ |------------| ----------------- | ---------------- |
| [BoundingBox]            |            | YES               | -                |
| [Text::Formatted::Box]   | -          | YES               | YES              |
| [Text::Box]              | -          | -                 | YES              |
| [Graphics::CapStyle]     | YES        | -                 | -                |
| [Graphics::Dash]         | YES        | -                 | -                |
| [Table::Cells]           | -          | -                 | YES              |
| [Graphics::Color]        | YES        | -                 | -                |
| [Document::ColumnBox]    | -          | -                 | YES              |
| [Document]               | YES        | YES               | YES              |
| [Font]                   | -          | -                 | YES              |
| [Text::Formatted]        | -          | -                 | YES              |
| [Graphics]               | YES        | -                 | -                |
| [Images]                 | YES        | -                 | -                |
| [Images::Image]          | -          | YES               | -                |
| [Images::JPG]            | -          | YES               | -                |
| [Images::PNG]            | -          | YES               | -                |
| [ImageHandler]           | -          | YES               | -                |
| [Graphics::JoinStyle]    | YES        | -                 | -                |
| [Measurements]           | YES        | -                 | -                |
| [::Numeric]              | -          | -                 | YES              |
| [Text::Formatted::Parser]| -          | YES               | -                |
| [Graphics::Patterns]     | YES        | -                 | -                |
| [::Prawn]                | -          | YES               | -                |
| [Repeater]               | -          | -                 | YES              |
| [Document::Security]     | -          | -                 | YES              |
| [SoftMask]               | YES        | -                 | -                |
| [Stamp]                  | YES        | -                 | -                |
| [Table]                  | -          | -                 | YES              |
| [Text]                   | YES        | -                 | -                |
| [Graphics::Transformation] | YES      | -                 | -                | 
| [Graphics::Transparency] | YES        | -                 | -                |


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