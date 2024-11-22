#### Citation 1
Generated a response uing OpenAI, ChatGPT using the prompt "How to set up Django auth?"
The response was used in chartreuse/api_handling/users.py to help set up Django auth.

#### Citation 2
Generated a response using OpenAI, ChatGPT using the prompt "How to validate passwords in Django?"
The response was used in chartreuse/api_handling/users.py to help validate passwords in Django.

#### Citation 3
Generated a response using OpenAI, ChatGPT using the prompt "How to use swagger api documentation in Django?" and "How to create documentation using swagger to add additional information to the API, like a description, response, parameters, etc?" These responses were used in chartreuse/urls.py and chartreuse_admin/settings.py and chartreuse_admin/urls.py to set up the swagger routes.
We also used these generated responses in chartreuse/api_handling/users.py to add additional information to the API.

#### Citation 4
Generated a response using OpenAI, ChatGPT using the prompt "How to use the filter method to find users who exist in both the followers and following lists". The response was used in chartreuse/api_handling/friends.py to find the mutual followers/friends of a particular author.

#### Citation 5
Asked ChatGPT "how to put header at the top of a div container". I used the part of ChatGPT's response to add margin:0 in the div's css code in error_style.css. 2024-10-10.

#### Citation 6
Asked ChatGPT "how can I use this link to import the commonmark js package to my project? https://unpkg.com/commonmark@0.29.3/dist/commonmark.js", which was used to import commonmark.js in test.html (will be added to other html pages as per User Stories require). 2024-10-17. 

#### Citation 7
Generated a response using OpenAI, ChatGPT using the prompt "How do I get the image that the user uploaded for the post in an HTML form?" This was used to get the image that a user uploaded for a post.

#### Citation 8
Generated a response using OpenAI, ChatGPT using the prompt "POST /chartreuse/homepage/authors/https%3A%2F%2Ff24-project-chartreuse-b4b2bcc83d87.herokuapp.com%2Fauthors%2F6/posts/https%3A%2F%2Ff24-project-chartreuse-b4b2bcc83d87.herokuapp.com%2Fauthors%2F5%2Fposts%2F1/like-post HTTP/1.1" 403 2549" This response was used to add a method in JavaScript called `getCookie` that gets the csrftoken from the sites cookies.

#### Citation 9
Generated a response using OpenAI, ChatGPT using the prompts: "i have a django user with username and password. im using check_password with my unhashed string password but it always returns false" to which the agent suggested string trimming to verify. Furthermore the result didn't work so it was reprompted with: "im using it for a tyest in which i create the user object" to which chatgpt informed us that in order for the password to be hashed correctly, a user object in a test must be made with create_user. This was utilized in test_settings_functionality.py

#### Citation 10
Asked OpenAI, ChatGPT how I can import an unpkg link (which is a JS module) in an html file for importing commonmark.js in base.html, "how do I import a unpkg link in html?", 2024-10-31.

#### Citation 11
Asked OpenAI, ChatGPT how I can use querySelectorAll() with the current code for rendering commonmark on all posts shown, 2024-11-02,
```
var postString = document.querySelectorAll("p.cm_text")
var markString = postString.textContent;

why can't this JS code access the textContent in the html class element named cm_text?
```
```
var postStrings = document.querySelectorAll("p.cm_text");
var markStrings = Array.from(postStrings).map(function(post) {
     return post.textContent;
});

// Now markStrings is an array of text content from each <p class="cm_text">
console.log(markStrings);

how can I do this but return a new string for each node in the array?",
```
```
what is .map(function(post)?
```

#### Citation 12 
Asked OpenAI, ChatGPT how I can resize an img in an html file to be within the margins. Used the first suggestion of `max-width` and `height`, "how can I make an image in html stay within the margins with css", 2024-11-03. 

#### Citation 13
Asked OpenAI, ChatGPT how I can keep the background image fixed when the user scrolls and be a consistent size between different HTML pages, "in css, how can I make the background image fixed and cover the whole screen space?", 2024-11-06.

#### Citation 14
Asked OpenAI, ChatGPT about how to keep a button to the right side of the column and used the `ms-auto` solution in profile.html, "how do I keep a button to the right side of a column with bootstrap?", 2024-11-11.

#### Citation 15 
Asked OpenAI, ChatGPT how to change the colour of a link-primary element in profile.html and profile_page.css, "what is link-primary in bootstrap?" and "how can I override the color in link-primary if I used CDN link to import bootstrap?", 2024-11-11. 

#### Citation 16
Asked OpenAI, ChatGPT how to keep the contents of they html page within the screen (not get cut off). Used the `min-vh-100` solution in add_post.html, "how can I make sure a bootstrap container fits in the screen?", 2024-11-13

#### Citation 17 
Asked OpenAI, ChatGPT what the following code means in Bootstrap: 
```
<div class="col-3 offset-8">

what does this code in bootstrap mean?
```
and also asked "what if I have 1 element in the grid with offset-4 and another with offset-8? What does that look like?" for information about the positioning of the buttons on discover_authors.html, 2024-11-21.

#### Citation 18
 Asked OpenAI, ChatGPT how I can make a button redirect me to a specific page using JS, "how can I make a button take me to a specific page with JS?" and "it says the function goToPage() is undefined. How do I fix this?", followed the addEventListener solution on discover_authors.html, 2024-11-21.

#### Citation 19
Asked OpenAI, ChatGPT how to make a functional back button with JS for edit-post page, "how to make a back button with JS", 2024-11-21.

#### Citation 20
Asked OpenAI, ChatGPT how to add a scroll bar to the card element (Bootstrap and HTML) for discover-nodes page, "how do I add a vertical scrollbar to a bootstrap card element?", 2024-11-21. 