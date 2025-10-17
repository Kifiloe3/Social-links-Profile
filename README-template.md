# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)
- [Acknowledgments](#acknowledgments)


## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![](./image-prieview.png)


### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS properties

### What I learned

- The importance os structuring your project using semantIc tags,naming containers with words that are easy to read and not confusing.
- The Importance of presidency when it comes to applying styles 
-To create external files for frontend mentor projects to avoid having a file that is not looking neat with html and styles being applied to one page. 
To see how you can add code snippets, see below:

```html

<section class="jessicas-profile-picture">
      <img src="assets/images/avatar-jessica.jpeg" alt="An image of black girl with a big beautiful">
    </section>

```
```css
.jessicas-profile-picture img  {
      display: block;      
    margin-left: auto;   
    margin-right: auto;  
    border-radius: 50%;
    height: 88px;
    width: 88px;}

```
```css
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Jessica Profile</title>
  <link rel="stylesheet" href="styles.css">
</head>
```
```css

@media (max-width: 768px) {
  body {
    padding: 100px 24px;
    min-height: 100vh;
  }

  main {
    width: 100%;
    max-width: 320px;
    padding: 24px;
    text-align: center;
    margin: 0 auto;
  }

  .desktop-image { display: none; }

  .jessicas-profile-picture img {
    width: 100%;
    max-width: 88px;
    border-radius: 50%;
    display: block;
    margin: 0 auto;
  }

  .profile-info p, h3 { max-width: 279px; margin: 8px auto; }

  button {
    width: 100%;
    height: 45px;
    border-radius: 8px;
    border: none;
    font-weight: bold;
    margin-top: 16px;
  
}}
```


If you want more help with writing markdown, we'd recommend checking out [The Markdown Guide](https://www.markdownguide.org/) to learn more.

**Note: Delete this note and the content within this section and replace with your own learnings.**

### Continued development

- I want to practice creating layouts that work seamlessly across mobile, tablet, and desktop.
- I want to strengthen my understanding of CSS precedence to avoid style conflicts.
- Using clear class names and semantic structure to make styles easier to manage.


### Useful resources

- [ChatGPT](https://chatgpt.com) - Chatgpt helped me showing me shortcuts of applying  css styles,and helped  me with this project to look exactly as wanted  by helping with applying styles where i was struggling.

- [Figma](https://www.figma.com) - Figma helped with giving me frontend mentor projects to design and giving styles that i need to apply to make the project look exactly.


## Author

- Website - [Add your name here](https://www.your-site.com)
- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/yourusername)
- Twitter - [@yourusername](https://www.twitter.com/yourusername)



## Acknowledgments

My facilitator, Xolani Dube, consistently assists me in completing this project whenever I encounter difficulties or have trouble applying certain styles.

