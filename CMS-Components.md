# CMS Components

## JavaScript

### [CharacterCounter](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/CharacterCounter.js)

Displays characters remaining from a given total. Used with form inputs. Adds classes when active/above/below/equal the total character allowance.

* Tests [y]
* Accessibility tested [n]
* CMS only [n]

### [Dialog](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/Dialog.js)

Displays a Modal dialog using the HTML5 `<dialog>` element. Uses [dialogPolyfill](https://github.com/GoogleChrome/dialog-polyfill) for backwards compatibility (full browser compatibility hasn't been tested).

* Tests [y]
* Accessibility tested [n]
* CMS only [n]

### [ElementFilter](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/ElementFilter.js)
Used to toggle display of elements within a container.

* Tests [y]
* Accessibility tested [n]
* CMS only [n]

### [ElementHider](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/ElementHider.js)

Removes a class from an element after a set duration. On the CMS it is used in [conjunction with CSS3 transitions](https://github.com/moneyadviceservice/cms/blob/master/app/assets/stylesheets/comfortable_mexican_sofa/admin/components/_alert.scss#L5) to fade out and hide status messages.

* Tests [y]
* Accessibility tested [n]
* CMS only [n]

### [MirrorInputValue](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/MirrorInputValue.js)

Mirrors the entered value of an `<input>` into a target `<input>`. If the target `<input>` is updated, then the link between the two is broken and any further updates aren't copied into the target. This is used on the CMS to auto-populate the Meta title input when the user enters an Article title. The link breaking could be made an optional and controlled via the component's config.

* Tests [y]
* Accessibility tested [n]
* CMS only [n]

### [Popover](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/Popover.js)

A dynamic tooltip component. Extends Collapsable. Used on CMS for inline menus/activity log popup. Options for horizontal/vertical alignment , top/right/bottom/left positioning and hide on blur.

* Tests [y]
* Accessibility tested [n] - Has accessibility from Collapsable but needs further review.
* CMS only [n]

### [SelectSubmitter](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/SelectSubmitter.js)
Submits a form when a `<select>` box value is changed.

* Tests [y]
* Accessibility tested [n] - But shouldn't provide any accessibility concerns.
* CMS only [n]

### [URLToggler](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/SelectSubmitter.js)

Changes the URL of the page based on which radio button is selected. In the CMS this is used in conjunction with the CSS toggle button component, but they can be used independently of one another.

Tests [n]

* Accessibility tested [n] - But shouldn't provide any accessibility concerns.

* CMS only [n]

### [WordCount](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/WordCount.js)

Displays a live word count. This is currently restricted to a `contentEditable` element but could be easily updated to work with form inputs.

* Tests [y]
* Accessibility tested [n]
* CMS only [n]

### Utilities

[filterEvent](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/utils/filterEvent.js)

Used to filter events from `eventsWithPromises`.

## CSS

Image previews for these components can be found within this repo.

### [Toggle](https://github.com/moneyadviceservice/cms/blob/master/app/assets/stylesheets/comfortable_mexican_sofa/admin/components/_toggle.scss)

Enhances two radio buttons to provide a toggle switch (similar to iOS toggles).

* Accessibility tested [n] - Should work fine with screen readers as it uses standard radio buttons. Further testing is required to assess Dragon Naturally Speaking compatibility.

### [Dialog](https://github.com/moneyadviceservice/cms/blob/master/app/assets/stylesheets/comfortable_mexican_sofa/admin/components/_dialog.scss)

CSS companion to [Dialog.js](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/Dialog.js).

### [Grid List](https://github.com/moneyadviceservice/cms/blob/master/app/assets/stylesheets/comfortable_mexican_sofa/admin/components/_grid-list.scss)

Provides a pseudo-table options grid.

### [Pagination](https://github.com/moneyadviceservice/cms/blob/master/app/assets/stylesheets/comfortable_mexican_sofa/admin/components/_pagination.scss)

Simple pagination component.

### [Popover](https://github.com/moneyadviceservice/cms/blob/master/app/assets/stylesheets/comfortable_mexican_sofa/admin/components/_popover.scss)

CSS companion to [Popover.js](https://github.com/moneyadviceservice/cms/blob/master/app/assets/javascripts/comfortable_mexican_sofa/admin/modules/Popover.js).