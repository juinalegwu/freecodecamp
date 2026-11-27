# Understanding HTML Attributes

An attribute is a value placed inside the opening tag of an HTML element.

Basic syntax:

`<element attribute="value"></element>`

The attribute name is followed by an equal sign (=) and a value in quotes.

## 1. The Anchor Element

The `a` element, also known as the anchor element, is used to create hyperlinks.

The `href` attribute makes a link work by specifying its destination URL.

The `target="_blank"` attribute enables the link to open in a new browser tab.

- `href`: specifies the destination.
- `target`: specifies where the link opens.
- `_blank`: tells the browser to open the link in a new tab or browsing context.

Example:

`<a href="https://www.freecodecamp.org">Visit freeCodeCamp</a>`

- `<a>` creates a link.
- `href` is the attribute.
- `https://www.freecodecamp.org` is the attribute value.
- `Visit freeCodeCamp` is the clickable text.

## 2. Image Attributes

The `src` and `alt` attributes are used to specify the source of an image and provide alternative descriptive text.

- `src`: identifies the image source.
- `alt`: describes the image and helps people using screen readers understand it.

Example:

`<img src="my-photo.jpg" alt="A photograph of Juliet">`

## 3. Boolean Attributes

Boolean attributes work based on whether the attribute is present or absent.

- `checked`: makes a checkbox checked by default.
- `disabled`: prevents normal interaction.
- `readonly`: prevents the user from editing a field.
- `required`: requires a value before normal form submission.

Example:

`<input type="checkbox" checked>`

## 4. Practical Exercises

### Exercise 1: Hyperlink

Create a link to https://www.google.com.

The clickable text should be Visit Google, and it should open in a new tab.

`<a href="https://www.google.com" target="_blank">Visit Google</a>`

### Exercise 2: Image

Create an image element with:
- Image source: `my-photo.jpg`
- Alternative text: `A photograph of Juliet`

`<img src="my-photo.jpg" alt="A photograph of Juliet">`

### Exercise 3: Checkbox

Create a checkbox that is checked by default.

`<input type="checkbox" checked>`

### Exercise 4: Button

Create a disabled button displaying Submit Application.

`<button disabled>Submit Application</button>`