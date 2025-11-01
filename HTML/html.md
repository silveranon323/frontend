# HTML Notes

**HTML:** Hyper Text Markup Language  

**Code Editors:** Visual Studio Code, Notepad, or any text editor (recommended: VS Code).  

**World's First Website:** [http://info.cern.ch/hypertext/WWW/TheProject.html](http://info.cern.ch/hypertext/WWW/TheProject.html)

**Tags:** Used to give semantic meaning to a website.

---

## Headings

- `<h1>`: Highest priority heading (only one per webpage).  
- `<h2>`: Priority after `<h1>`.  
- `<h3>`: Priority after `<h2>`.  
- `<h4>`: Priority after `<h3>`.  
- `<h5>`: Priority after `<h4>`.  
- `<h6>`: Lowest priority heading.

---

## Text and Line Tags

- `<p>`: Used to display simple content on a webpage.  
- `<hr>`: Horizontal Rule — creates a horizontal line.  
- `<br>`: Line break (self-closing tag).

---

## Lists

Lists can be created in two ways:  
1. **Ordered List (`<ol>`)**  
2. **Unordered List (`<ul>`)**

Example:
```html
<ol>
  <li>Milk</li>
  <li>Sugar</li>
</ol>

<ul>
  <li>Milk</li>
  <li>Sugar</li>
</ul>
```
## Hyperlinks
Created using the `<a>` tag.
Example:
```
<a href="https://example.com">Visit Example</a>
<a href="https://example.com" target="_blank">Visit Example (New Tab)</a>
```
Attributes:

`href`: Specifies the link URL.

`target="_blank"`: Opens the link in a new tab.

Images

The <img> tag displays an image on a webpage.

Attributes:

`src`: Path to the image.

`width`: Sets the width.

`height`: Sets the height.

`alt`: Alternate text if the image fails to load (also used by screen readers).

Example:
```<img src="image.jpg" width="300" height="200" alt="Sample Image">```

## Tables

Tables are created using the <table> tag.

Tags Used:

`<tr>`: Creates a new row.

`<td>`: Inserts table data.

`<th>`: Creates a table heading.

`<thead>`, `<tbody>`, `<tfoot>`: Define table header, body, and footer sections.

Example:
```
<table border="1">
  <thead>
    <tr>
      <th>Name</th>
      <th>Age</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>John</td>
      <td>25</td>
    </tr>
  </tbody>
</table>
```

## FilePaths

Relative Path: Refers to files located within the same folder or project.

Absolute Path: Full system or URL path to a file.

## BoilerPlate Code:
Html5 Boilerplate Structure
```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
  </head>
  <body>
    <!-- Content here -->
  </body>
</html>
```
Explanation:

`<!DOCTYPE html>`: Declares the document as HTML5.

`<html lang="en">`: Specifies language as English.

`<head>`: Contains metadata and external links.

`<body>`: Displays the main content.

`<meta charset="UTF-8">`: Supports multiple-byte characters.

`<meta name="viewport" content="width=device-width, initial-scale=1.0">`: Enables responsiveness on all devices.

## Div, Class, and ID

`<div>`: Acts as a container for grouping elements.

`class`: Groups multiple elements together (reusable).

`id`: Unique identifier (cannot be repeated).

```
<div class="container" id="main">
  <p>This is a section inside a div.</p>
</div>
```

## Basic Page Structure

Header: Contains navigation links.

Body: Contains main content.

Footer: Contains extra information or credits.

## Forms

Forms are created using the `<form>` tag.
They contain input elements for user data collection.

**Attributes of** `<input>`:

type: Specifies input type (text, password, email, etc.).

name: Defines a unique name for backend mapping.

Example:
```
<form>
  <label for="name">Name:</label>
  <input type="text" id="name" name="username">
  <input type="submit" value="Submit">
</form>
```

## Radio Buttons

Used to allow single selection among multiple options.

Example:
```
<label for="male">Male</label>
<input type="radio" id="male" name="gender" value="male">

<label for="female">Female</label>
<input type="radio" id="female" name="gender" value="female">
```

Note: The for attribute in `<label>` and the id of the `<input>` must match to make it clickable.

## Checkboxes

Used for multiple selections in a form.

Examples:
```
<label for="html">HTML</label>
<input type="checkbox" id="html" name="course" value="HTML">

<label for="css">CSS</label>
<input type="checkbox" id="css" name="course" value="CSS">
```
## Media Tags
HTML5 supports embedding audio and video directly.

Audio Example:

```<audio controls>
  <source src="./aud.mp3" type="audio/mp3">
  Your browser does not support the audio element.
</audio>
```

Video Example:
```
<video controls>
  <source src="./vid.mp4" type="video/mp4">
  Your browser does not support the video element.
</video>
```


Embedding YouTube Videos

Use the `<iframe>` tag to embed YouTube videos.
Example:
```<iframe src="https://www.youtube.com/embed/ybgU320cUcE" allowfullscreen></iframe>```

## Summary

- HTML is the foundation of every webpage.  
- It defines the structure and content using tags.  
- Always start with the boilerplate structure.  
- Use semantic tags for better SEO and accessibility.  
- Practice writing clean and well-indented HTML code.

---

## HTML Best Practices

- Use meaningful and semantic tag names for better readability.  
- Always close tags properly (except self-closing tags like `<br>` or `<img>`).  
- Add `alt` text for all images to improve accessibility.  
- Keep indentation consistent for cleaner code.  
- Use external CSS and JavaScript files instead of inline code.  
- Validate your HTML using [W3C Validator](https://validator.w3.org/).  
- Use proper heading hierarchy (`<h1>` to `<h6>`) for structure and SEO.  
- Use comments wisely to explain code sections.

---

## Next Steps

- Learn **CSS** to style and design your HTML pages.  
- Explore **HTML5 semantic elements** like `<header>`, `<footer>`, `<section>`, and `<article>`.  
- Experiment with **forms**, **tables**, and **media tags**.  
- Build small projects like a **portfolio website**, **resume page**, or **landing page**.  
- Practice writing responsive layouts using **meta viewport** and **CSS Flexbox/Grid**.


