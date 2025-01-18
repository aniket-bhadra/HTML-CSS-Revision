# html revise

multiple <meta> tags are used for different purposes. Each tag serves a specific function, like setting the character encoding, viewport settings, SEO keywords, or page description.
<meta charset="UTF-8"> <!-- Defines character encoding -->
<meta name="viewport" content="width=device-width, initial-scale=1.0"> <!-- Responsive design -->
<meta name="description" content="This is a sample webpage."> <!-- Page description -->
<meta name="keywords" content="HTML, CSS, JavaScript"> <!-- SEO keywords -->
<meta name="author" content="Your Name"> <!-- Author info -->

Wrapping an <a> Tag
Always put elements inside <a> to make them clickable.
<a href="https://example.com"><h1>Click Me</h1></a>
<a href="https://example.com"><img src="image.jpg" alt="Example"></a>
Placing <a> inside <h1> works but is not always best.

formnovalidate in HTML
<form action="/submit">
  <input type="email" required>
  <button type="submit">Submit</button>
  <button type="submit" formnovalidate>Submit Without Validation</button>
</form>

If you click the "Submit Without Validation" button (which has formnovalidate), the form will submit even if the email field is empty or invalid.
formnovalidate is useful for buttons like "Skip Validation" or "Save as Draft."

# Css revise
If there are multiple <h3> tags, I can give each a different single ID and style them separately, but I cannot give them the same ID or multiple IDs to one element. Every ID in an HTML page must be unique.

## Pseudo-elements
p::first-line {
  border: 1px solid #ff0000;
}

p::first-letter {
  border: 1px solid #ff0000;
}

h1::before {
  content: url(smiless.gif);
}

h1::after {
  content: url(smiless.gif);
}

 <!-- Inserts content before/after an element.  -->

::marker {
  border: 1px solid red;
}

<!-- Styles the bullets (<ul>) or numbers (<ol>). -->
::selection {
  border: 1px solid yellow;
}

<!-- Styles text when selected. -->

##  Pseudo-classes

Anchor Pseudo-classes
a:link {
  color: purple;
}
- **`a:link`** → Applies to unvisited links (default state).  
- **`a:visited`** → Applies after the link has been clicked and visited.  
- **`a:hover`** → Applies when the mouse is over the link.  
- **`a:active`** → Applies while clicking (mouse button pressed but not released).

input:focus {
  background-color: red;
}

tooltip on hover

p {
  display: none;
  background-color: red;
}

div:hover p {
  display: block;
}

here The selector div:hover p or div:hover h3 only targets the p or h3 inside the specific div that is being hovered. It will not affect all p or h3 elements on the page, only those within the hovered div.
 and to select multiple elements while hovering div-
  need to specify div:hover each time, like
  
  div:hover p, div:hover h3, div:hover h6 {
  display: block;
}

You can't just do div:hover p, h6 because the div:hover only applies to its immediate children, not globally. 


the margin is not included in the box's total size. It is the space outside the box, affecting the layout but not the size calculation itself.,so When calculating the total size of a box, you include the height, width, padding, and border, but not the margin.

### url encoding
In a URL, ? marks the start of a query string, and & separates multiple parameters. 
%40 is the URL-encoded form of the @ symbol,
(space)	%20
#	%23
=	%3D
&	%26
?	%3F
/	%2F
:	%3A
+	%2B
%	%25
These encodings ensure special characters are safely transmitted in URLs.
so, 

- `?` starts the query string.  
- Parameters are in `key=value` format.  
- `&` separates multiple `key=value` pairs.  
- Special characters are encoded (e.g., `@` → `%40`, space → `%20`).  

Everything else (letters, numbers) stays unchanged. ✅

the URL-encoded string for firstName=robi & email=robi@gmail is--
?firstName=robi&email=robi%40gmail

