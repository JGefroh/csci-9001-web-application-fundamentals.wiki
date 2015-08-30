# Lesson 1: FUNdamentals
The basics of websites and the internet.

## Outcomes
By the end of this lesson, you should be able to:  
1. Explain what a website is.  
2. Explain how a website's files are delivered to your computer.  
3. Explain the difference between HTML, CSS, and JS files, and how they interact.  
4. Create a basic website.  


## What is a Website, according to a typical user?
A website is...
* Something on the internet you go on to get information or perform an action.

## What is a Website, according to a web server?
A website is...
* A collection of folders and files stored on a server.
* Delivered to your internet browser when it is specifically requested.

## What is a Website, according to a developer?
A website is...
* A collection of plain-text files that your browser interprets and displays.
* These files `link` to each other.
* When the browser encounters one of these links, it goes and requests the file.
* A website is a web of files with links to each other, all interpreted by the browser.

### How does your computer get a website?
Your internet browser makes a `request`, which the service gives a `response` to:
  * Browser `REQUEST`: Please `GET` me `images/potato.jpg`
  * Server `RESPONSE`: `OK - 200`, here is `images/potato.jpg`

The browser and server both follow a `protocol`, a standardized way of communicating, called `HTTP - Hypertext Transfer Protocol`.

### What happens when a user goes to google.com?
On a typical website, the following occurs:  
1. User goes to www.google.com.  
2. Browser translates `www.google.com`, a domain name, into an `IP address` via `DNS Resolution`.  
3. Browser makes a `GET` request to the server for the file `google.com/index.html`.  
4. The web server responds with the contents of the file, which is in plain-text.  
5. The browser parses the HTML code in index.html.  
6. During parsing the browser finds references to other files like `<img src="images/logo.jpg" />` or `<link src="stylesheet.css" />`.  
7. The browser makes 'GET' requests for those files as well.  
8. The browser intreprets what it has received and displays it to the user.  

### What is a HTML file?
An HTML file is a text-file written in a markup language called HyperText Markup Language. It defines the structure of a page.

### What is a CSS file?
A CSS file is a plain-text file called a cascading style sheet. It defines `properties` and `values` that are applied to specific sections of HTML chosen by `selectors`.  
Below is an example of CSS code changing the background color of all elements with a class called `red`:
```
.red {
   background-color: red;
}
```

### What is a Javascript file?
A JavaScript file is a plain-text file that contains JavaScript code. It runs on the user's web browser, and has access to the current window/website. You can use it to dynamically change parts of the website, contact the server, etc.