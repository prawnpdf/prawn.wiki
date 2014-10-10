This roadmap will outline the path to Prawn 2.0. It's a work in progress!

* All features with open [confirmed bugs](https://github.com/prawnpdf/prawn/issues?q=is%3Aopen+is%3Aissue+label%3Abug-confirmed) need to either be fixed, gracefully degraded, extracted, 
or removed from Prawn entirely before the 2.0 release. (This doesn't imply that prawn will be bug free (far from it!), but that we won't go into 2.0 with a backlog of unresolved issues).

* API Documentation and manual need to be comprehensively audited for formatting issues, unclear or incorrect information, etc.

* Prawn should not directly implement PDF features, but instead rely on PDF::Core wrapper functions for all PDF-related operations. (i.e. we should ban calls to `add_content` or direct manipulation of the PDF object store in Prawn if possible) 

* PDF::Core should not implement derived functionality or state. For example, PDF::Core should implement `curve` but not `circle`, should implement `draw_text!` but not `text_direction`, etc. Every feature and piece of state in `PDF::Core` should be documented with a reference to a section of the PDF specification... if that doesn't exist, it doesn't belong there!


 