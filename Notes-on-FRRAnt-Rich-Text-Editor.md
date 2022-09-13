FRRAnt uses [Quilljs](https://quilljs.com/) to provide a WYSIWYG text editor for various form fields including original text content and Antiquarian introductions.

Using it in a form requires the following steps:

* The form field representing the text content stored in the database is rendered on the page as a hidden field. For an example, see research/base_create_form.html where the forms.original_text.content field is rendered as a bootstrap field with class "d-none".
* The form then also includes `research/partials/rich_text_editor.html`, to which the content field is also passed.
* The rich text editor template adds a div with class "editor-area", which contains a div with class `rich-editor` and a data-for attribute set to field.auto_id (this corresponds to the id given to the hidden bootstrap field created earlier)
* The editor itself is initialised on page load (see project.js). The `initRichTextEditors` function finds all elements with the class `.rich-editor` and calls an initRichTextEditor function for each element.
* Towards the end of the init function, data from the hidden form field is passed to the editor by following the reference to the fields id held in the data-for attribute:

```
var for_id = $item.data("for");
var $for = $(`#${for_id}`);
var html = $for.text();
$item.find(".ql-editor").html(html);
```

## Quill modules
Two Quill modules are added during initialisation of the rich text editor: a customised toolbar (including additional buttons to add vincula), and the quill-mentions module (a third-party module). Mentions and apparatus critici are enabled by adding `enable-mentions` and `enable-apparatus-criticus` to the inner div in `rich_text_editor.html`