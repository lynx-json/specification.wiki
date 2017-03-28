Feature Status by Project
=================================================

| Feature | Project | Status | Notes |
| ---     | ---     | ---    | ---   |
| *Realm* | Specification | ✓ | Stable |
|         | Lynx Parser   | ✓ | Implemented and unit tested for both inline and media-type parameter. |
|         | Lynx Docs     | Pending Issue | Realm works well for folder-derived realms. I'm not sure how it's supposed to work for absolute realms or attempts to override the default. In any event, it requires documentation. |
|         | JSUA Lynx     |  |
| *Base URI* | Specification | ✓ | Stable |
|            | Lynx Parser   | ✓ | Implemented and unit tested for both inline and media-type parameter. |
|            | Lynx Docs     | Pending Issue | Base is included in the value when expanding a document-level value. |
|            | JSUA Lynx     |  |
| *Focus* | Specification | ✓ | Documented |
|         | Lynx Parser   | Pending Issue | Not Implemented |
|         | Lynx Docs     | Pending Issue | Not Implemented |
|         | JSUA Lynx     |  |  |
| *Context* | Specification | Pending Issue | Not Documented |
|           | Lynx Parser   | Pending Issue | Not Implemented |
|           | Lynx Docs     | Pending Issue | Not Implemented |
|           | JSUA Lynx     |  |
| *Visibility* | Specification | ✓ | Stable |
|              | Lynx Parser   | - |
|              | Lynx Docs     | - |
|              | JSUA Lynx     |  |
| *Name*       | Specification | ✓ | Stable |
|              | Lynx Parser   | - |
|              | Lynx Docs     | - |
|              | JSUA Lynx     |  |
| *Hints*      | Specification | ✓ | Stable |
|              | Lynx Parser   | - |
|              | Lynx Docs     | - |
|              | JSUA Lynx     |  |
| *Content Hint* | Specification | ✓ | Stable |
|                | Lynx Parser   | - |
|                | Lynx Docs     | Pending Issue | Missing partial |
|                | JSUA Lynx     |  |
| *Text Hint* | Specification | ✓ | Stable |
|             | Lynx Parser   | - |
|             | Lynx Docs     | Pending Issue |
|             | JSUA Lynx     |  |
| *Line Hint* | Specification | ✓ | Stable |
|             | Lynx Parser   | - |
|             | Lynx Docs     | Pending Issue | Missing partial |
|             | JSUA Lynx     |  |
| *Label Hint* | Specification | ? | I recall conversations about restricting `label` to text, but I don't recall where we ended up. It's currently documented as text, container, or content. |
|              | Lynx Parser   |  |
|              | Lynx Docs     | ? | We have a label partial with a text base hint. |
|              | JSUA Lynx     |  |
| *Image Hint* | Specification | ✓ | Stable |
|              | Lynx Parser   | - |
|              | Lynx Docs     | ✓ | Stable |
|              | JSUA Lynx     |  |
| *Container Hint* | Specification | Pending Pull Request | Removed `scope`. |
|                  | Lynx Parser   | - |
|                  | Lynx Docs     | Pending Issue | Missing partial |
|                  | JSUA Lynx     |  |
| *Header Hint* | Specification | ✓ | Stable |
|               | Lynx Parser   | - |
|               | Lynx Docs     | Pending Issues | The header partial has some remaining issues. |
|               | JSUA Lynx     |  |
| *Complement Hint* | Specification | ✓ | Stable |
|                   | Lynx Parser   | - |
|                   | Lynx Docs     | ✓ | Stable |
|                   | JSUA Lynx     |  |
| *Group Hint* | Specification | ✓ | Documented |
|              | Lynx Parser   | - |
|              | Lynx Docs     | ✓ |
|              | JSUA Lynx     |  |
| *List Hint* | Specification | ✓ | Documented |
|             | Lynx Parser   | - |
|             | Lynx Docs     | ✓ |
|             | JSUA Lynx     |  |
| *Table Hint* | Specification | ✓ | Documented |
|              | Lynx Parser   | - |
|              | Lynx Docs     | ✓ |
|              | JSUA Lynx     |  |
| *Card Hint* | Specification | ✓ | Documented |
|             | Lynx Parser   | - |
|             | Lynx Docs     | ✓ |
|             | JSUA Lynx     |  |
| *Form Hint* | Specification | ✓ | Stable |
|             | Lynx Parser   | - |
|             | Lynx Docs     | ✓ |
|             | JSUA Lynx     |  |
| *Link Hint* | Specification | ✓ | Stable |
|             | Lynx Parser   |  |
|             | Lynx Docs     |  |
|             | JSUA Lynx     |  |
| *Submit Hint* | Specification | ✓ | Stable |
|               | Lynx Parser   |  |
|               | Lynx Docs     |  |
|               | JSUA Lynx     |  |
| *Children* | Specification | ✓ | Stable |
|            | Lynx Parser   | ✓ |
|            | Lynx Docs     | ✓ |
|            | JSUA Lynx     |  |
| *Labeled By* | Specification | ✓ | Stable |
|              | Lynx Parser   | - |
|              | Lynx Docs     | - |
|              | JSUA Lynx     |  |
| *Input*    | Specification | ✓ | Stable |
|            | Lynx Parser   | - |
|            | Lynx Docs     |  | Creating a container input is awkward. |
|            | JSUA Lynx     |  |
| *Validation* | Specification | ✓ | Stable |
|              | Lynx Parser   | - |
|              | Lynx Docs     | - |
|              | JSUA Lynx     |  |
| *Validation: Required* | Specification | ✓ | Stable |
|                        | Lynx Parser   | - |
|                        | Lynx Docs     |  |
|                        | JSUA Lynx     |  |
| *Validation: Text*     | Specification | ✓ | Stable |
|                        | Lynx Parser   | - |
|                        | Lynx Docs     |  |
|                        | JSUA Lynx     |  |
| *Validation: Number*   | Specification | ✓ | Stable |
|                        | Lynx Parser   | - |
|                        | Lynx Docs     |  |
|                        | JSUA Lynx     |  |
| *Validation: Content*  | Specification | ✓ | Stable |
|                        | Lynx Parser   | - |
|                        | Lynx Docs     |  |
|                        | JSUA Lynx     |  |
| *Submitter* | Specification | ✓ | Stable |
|             | Lynx Parser   | - |
|             | Lynx Docs     |  |
|             | JSUA Lynx     |  |
| *Data Properties* | Specification | ✓ | Stable |
|                   | Lynx Parser   | ✓ |
|                   | Lynx Docs     | Pending Issues | There is currently no way to identify a custom property as a data property. |
|                   | JSUA Lynx     |  |
| *Spec Properties* | Specification | ✓ | Stable |
|             | Lynx Parser   | - |
|             | Lynx Docs     | Pending Issues | Qualified spec property names do not work with partial `spec.*` syntax. General testing required. |
|             | JSUA Lynx     |  |
| *Scope* | Specification | Pending Issue | Need to document the fact that `scope` may be either a realm or a location. |
|           | Lynx Parser   | Pending Issue | Not Implemented |
|           | Lynx Docs     | Pending Issue | Not Implemented |
|           | JSUA Lynx     |  |
| *Marker* | Specification | Pending Issue | Need to consider removing hint in favor of spec property. Need to document. |
|           | Lynx Parser   | Pending Issue | Not Implemented |
|           | Lynx Docs     | Pending Issue | Not Implemented |
|           | JSUA Lynx     |  |
