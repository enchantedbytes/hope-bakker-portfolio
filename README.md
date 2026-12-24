#Hope Bakker Print and Print & Editorial Portfolio Archive

##Project Purpose: To share previous design, art, and writing.

##The portfolio holds original artwork, photos, collages, graphics, and published articles. Each artwork and article was used for a different audience and as such displays versatility in speaking to a wide range of groups. By sharing this project you will get to know a bit about the artist, author, and person.

##For Developers and Contributors: Know that I began this journey to host the Flip book on Github out of frustration with another platform and as an exercise in how posting it here might be done. The prompt I used with Claude Sonnet 5.6 generated a flip book from an existing PDF version of the portfolio. The prompt yielded a zip file that would not work with the platform where my website is hosted. In short, I was provided an opportunity to learn about GitHub. The Claude code for the flip book had code that displayed text that said the book was opening on each page. I worked with Visual Studio Code to remove the displayed text, access GitHub, and how to get the project link from GitHub for posting. I then posted it to the thumbnail of my portfolio on my website: https://hopesthinktank.com/home/hopeswork/. 

##Pull Requests: In the realm of all of it, this is a small project, but if a flip book is what you are looking for then perhaps this is the thing. Please mind that the art, images, graphics, and articles do have certain copyrights.

##Known issues: 
There was an issue with the buttons for previous and next being overlapped by the content, Claude assisted in pinpointing code to remedy:
 1. HTML: wrap the book.

html
<div id="bookbox"><div id="book" aria-label="Portfolio flip book"></div></div>
2. CSS: add this line above #book {.

css
#bookbox { flex: 0 0 auto; }
3. JavaScript: in sizeBook(), replace the two book.style lines.

js
var box = document.getElementById("bookbox");
box.style.width = Math.floor(bw) + "px";
box.style.height = Math.floor(bh) + "px";

Tips on having it be more accessible would be great!

##Support Requested: This adventure into GitHub for a Flip book is only a beginning. If you have gotten this far in a README file and are still interested, I would appreciate kind and honest feedback at: https://hopesthinktank.com/contactus/. Thank you!
