Html:Hyper Text Markup Language
Code: Code editor -> visual studio code , notepad, anytexteditior but its better that you use Vscode.
World's first website : http://info.cern.ch/hypertext/WWW/TheProject.html
Tags:Used for giving the semantic meaning to our website.

h1:Heading with most priority(Note: In a webpage there should be only one h1 tag).
h2:priority after h1.
h3:priority after h2.
h4:priority after h3.
h5:priority after h4.
h6:priority after h6.

'<p>': it is used to display simple content on the webpage.
'<hr>': It stands for Horizontal Rule, which is used to give a horizontal line on the webpage.
'<br>':This tag is used to give line break or paragraph break it is also a self closing tag.

List in html can be achieved using two ways first is using ol(order list) tag and second is using ul(un-ordered list) tag.
Eg:

<!-- <ol>
<li>Milk</li>
<li>Sugar</li>
</ol>
<ul>
<li>Milk</li>
<li>Sugar</li>
</ul> -->

Creating Hyper-Links in html
In html hyper links are created using the anchor tag.
Eg:
<a href="website domain">Any text or desc </a>
<a href="website domain" target="_blank">Any text or desc </a>
Here target and href are the attributes or the properties of the html tags.
Here target="\_blank" this is used to open the link in a new tab.
<img>:This is used to diplay a picture on the webpage.
it has few attributes imp ones are:
src: this is the source path of the image file
width: this is to set the width of the image.
height:this is used to set the height of the image
alt: if link is broken or image is not reloaded then this is used to give the alternate text at the place of the image sometimes used for screen reader or for blind people.

Tables in html:
In html tables are created using the Table tag

<td>: It is used to insert data in to tables inside the table
<tr>: it is used to create a new row in the html table
the table tag has one more attribute called as border used to give border in our html table.
<th>: This tag inside table is used give the heading in table.
<thead>,<tbody>,<tfoot> used to describe the heading,body and footer of the html table.
FilePath in html:
There are two types of file path in html.
1. Relative Path:Path in which the files are contained
2.Absolute Path:whole actual path.

BoilerPlateCode:It's always recommended to write the boiler plate code.

<!DOCTYPE html>:It says that we are using the html5 for writing our code.
<html lang="en">: primary language of the website is english.
<body>:content to be displayed in the webpage.
<head>: content which are not displayed on the webpage mostly metadata.
<title>: Used to give the title of the website.
<meta name="viewport">:if not given viewport then it will display. in desktop version on smarphone.

<meta name="viewport" content="width=device-width" initial-scale="1.0">: Used to setup the width of the content on the devices. intial zoom 100%.
<meta charset="UTF-8">: 1byte,2byte,3byte,4byte all supported.

<div>:Its a container.help to group all different tags inside one common container.

class:used to group together same tags .
id:its used to uniquely select an element.
class can be repeated but id cannot be repeated its always unique.

Header:Contains nav links of the website.
Body:Contains the content of the website.
Footer:Rest of the information is inside the footer.

Forms in Html:
Forms are created in html using the form tag
it has input tag which is used to create input which also has a attribute type used to define the type of the input also conatains name attribute which is used to specify easy access fort the backend to get the details easily mapped

RadioButtons:
They are used to create selection buttons.
label for="something" and in the input id ="something" is used make them clickable
bydefault the value of radio button is on&off
so we use the value attrib inside radio button.

CheckBox:
THese are used for multiple selections in html forms.

Media Tag in html:
Useed for integrating media in our website like youtubevideo,audiofiles,videos.etc.
using <audio> tag we can use audio
using <video> tag we can add video in our html website.
<audio controls>
<source src="./aud.mp3" type="audio/mp3">
Your browser doesnot support audio.
</audio>
<video controls>
<source src="./vid.mp4" type="video/mp4">
Your browser doesnot support audio.
</video>
The above are the new way to use media in html5

how to embed youtube videos in our html webpage:
this is achieved using the iframe tag.
<iframe src="https://www.youtube.com/embed/ybgU320cUcE" allowfullscreen></iframe>
