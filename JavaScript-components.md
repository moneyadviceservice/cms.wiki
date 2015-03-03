## [AutoComplete](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/AutoComplete.js)

Wrapper class for Chosen autocomplete library.

## [CharacterCounter](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/CharacterCounter.js)

Displays characters remaining from a given total. Used with form inputs. Adds classes when active/above/below/equal the total character allowance.

* Tests [y]
* Accessibility tested [n]
* CMS only [n]

## [Dialog](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/Dialog.js)

Displays a Modal dialog using the HTML5 `<dialog>` element. Uses [dialogPolyfill](https://github.com/GoogleChrome/dialog-polyfill) for backwards compatibility (full browser compatibility hasn't been tested).

* Tests [y]
* Accessibility tested [n]
* CMS only [n]

## [ElementFilter](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/ElementFilter.js)
Used to toggle display of elements within a container.

* Tests [y]
* Accessibility tested [n]
* CMS only [n]

## [ElementHider](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/ElementHider.js)

Removes a class from an element after a set duration. On the CMS it is used in [conjunction with CSS3 transitions](https://github.com/moneyadviceservice/cms/blob/master/app/assets/stylesheets/comfortable_mexican_sofa/admin/components/_alert.scss#L5) to fade out and hide status messages.

* Tests [y]
* Accessibility tested [n]
* CMS only [n]

## [ImageManager](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/ImageManager.js)

Manages the state of the Image Dialog on the CMS. Extension of [InsertManager](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/InsertManager.js).

* Tests [y]
* Accessibility tested [n]
* CMS only [y]

## [InsertManager](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/InsertManager.js)

Manages the state of the Insert Link and Insert Image Dialogs on the CMS.

* Tests [y]
* Accessibility tested [n]
* CMS only [y]

## [LinkManager](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/LinkManager.js)

Manages the state of the Insert Link Dialog on the CMS. Extension of [InsertManager](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/InsertManager.js).

* Tests [y]
* Accessibility tested [n]
* CMS only [y]

## [ListSorter](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/ListSorter.js)

Enables drag 'n' drop sorting of a list (via [HTML5Sortable](https://github.com/voidberg/html5sortable)) and saves sorted list to an array within a `<input>` field, ready for passing to the backend.

* Tests [y]
* Accessibility tested [n]
* CMS only [n]

## [MASEditor](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/MASEditor.js)

Enables the article editor and its dependencies.

* Tests [y]
* Accessibility tested [n]
* CMS only [y]

## [MirrorInputValue](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/MirrorInputValue.js)

Mirrors the entered value of an `<input>` into a target `<input>`. If the target `<input>` is updated, then the link between the two is broken and any further updates aren't copied into the target. This is used on the CMS to auto-populate the Meta title input when the user enters an Article title. The link breaking could be made an optional and controlled via the component's config.

* Tests [y]
* Accessibility tested [n]
* CMS only [n]

## [Popover](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/Popover.js)

A dynamic tooltip component. Extends Collapsable. Used on CMS for inline menus/activity log popup. Options for horizontal/vertical alignment , top/right/bottom/left positioning and hide on blur.

* Tests [y]
* Accessibility tested [n] - Has accessibility from Collapsable but needs further review.
* CMS only [n]

## [Scheduler](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/Scheduler.js)

Gets the schedule data from the Article form.

* Tests [n]
* Accessibility tested [n]
* CMS only [y]

## [SelectSubmitter](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/SelectSubmitter.js)
Submits a form when a `<select>` box value is changed.

* Tests [y]
* Accessibility tested [n] - But shouldn't provide any accessibility concerns.
* CMS only [n]

## [SnippetInserter](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/SnippetInserter.js)

Inserts a text snippet (from [snippets model](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/snippets/snippets-model.js)) into a `<textarea>` at the cursor location.

* Tests [y]
* Accessibility tested [n]
* CMS only [n]

## [StickyElements](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/StickyElements.js)

Wrapper class for [fixed-sticky](https://github.com/filamentgroup/fixed-sticky).

* Tests [n]
* Accessibility tested [n]
* CMS only [n]

## [TagManager](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/TagManager.js)

Manages the Delete Tag Dialog.

* Tests [y]
* Accessibility tested [n]
* CMS only [y]

## [URLFormatter](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/URLFormatter.js)

Generates a slug based on the Article title and Article Page type and updates the slug input box.

* Tests [y]
* Accessibility tested [n]
* CMS only [y]

## [URLToggler](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/SelectSubmitter.js)

Changes the URL of the page based on which radio button is selected. In the CMS this is used in conjunction with the CSS toggle button component, but they can be used independently of one another.

* Tests [n]
* Accessibility tested [n] - But shouldn't provide any accessibility concerns.
* CMS only [n]

## [WordCount](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/WordCount.js)

Displays a live word count. This is currently restricted to a `contentEditable` element but could be easily updated to work with form inputs.

* Tests [y]
* Accessibility tested [n]
* CMS only [n]

## Custom [Scribe](https://github.com/guardian/scribe) plugins

### [scribe-plugin-image-inserter](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/scribe/scribe-plugin-image-inserter.js)

Inserts an image into an article.

* Tests [n]
* Accessibility tested [n]
* CMS only [y]

### [scribe-plugin-linkeditor](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/scribe/scribe-plugin-linkeditor.js)

Formats and inserts a link into an article.

* Tests [n]
* Accessibility tested [n]
* CMS only [y]

### [scribe-plugin-mastalk](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/scribe/scribe-plugin-mastalk.js)

Inserts snippets from [snippets model](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/mastalk/snippets-model.js) into an article.

* Tests [n]
* Accessibility tested [n]
* CMS only [y]

## Utilities

[filterEvent](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/utils/filterEvent.js)

Used to filter events from `eventsWithPromises`.