# Linters

## What are linters?

A linter is a tool that helps you make your code more readable, consistent and can find you errors. It also helps within teams to code in the same style and code quality.

## ESLint

I picked eslint because I really like the flexibility it gives you to use JS in your ejs files. It also one of the most popular linters and has a lot of documentation.

## Prettier 

I found prettier easier to customize settings and a bit easier to understand then ejs. But the ability to use js just makes EJS better for me.


## Template Engines

### What are templating engines?
Template engines are used to build web applications that are divided into different components. Templates also enable fast rendering of server-side data to be passed to the app.

I have researched template engines to find the best one that suits this project. The research I have done includes:

- Pug
- Handlebars
- EJS

#### EJS
EJS stands for Embedded JavaScript.

| Pros | Cons |
|------|------|
| Has the same logic as JS so it is way easier to read. Good for beginners as it closely resembles pure HTML. | The `<% %>` syntax is not very easy and quick to type/read. |
| It is one of the fastest engines. | Cryptic syntax. Much harder to read, especially for designers/HTML people who do not write JavaScript. |
| Provides a nice error handling system. It points to the line numbers where an error occurred. | |

#### Pug
Pug is a high-performance template engine.

| Pros | Cons |
|------|------|
| Implemented with JavaScript for Node.js and browsers. Templates are reusable in PHP and Python. | It is large/slow, requiring precompilation and extra steps. |
| Easy syntax. | Very error-prone. Unforgiving when it comes to indentation errors. |
| With Pug, you can quickly see the hierarchy overview of the template. | You cannot grab snippets from the internet to quickly see how something works because it has its own syntax. |

#### Handlebars
Handlebars is a simple templating language.

| Pros | Cons |
|------|------|
| Clean syntax. It is easy to read. | Not much support in text editors. |
| Easy to grab snippets from the internet and use them as examples. | Handlebars uses standard HTML syntax with its own `{{tags}}` for templating, which doesn't add much to readability and design speed. |
| Handlebars is available as a JavaScript library, a Django module, and as Java, Ruby, Scala, .Net, and PHP libraries, meaning it can be used for frontend and backend templating in the language of your choice. | Documentation can be difficult to use. Although the documentation exists and is reasonably extensive, it is not always clearly written. |

# Templating


## What templating engines did you research? 

I researched 2 different templating engines.
- EJS 
- Handlebars

These engines offer different ways to structure and generate dynamic HTML templates.

## Why did you pick a specific templating engine?

I decided to work with EJS as my chosen templating engine. Since I already used it in previous projects but also was its similarity to JavaScript, which made it easier for me to understand and work with. Since I was already familiar with JavaScript.

## What are useful features of the templating engine?

- Ability to embed JavaScript directly into the templates for dynamic rendering of data.
- You can create reusable template partials that can be included within other templates.
- You can set the template format rules.

## Handlebars 

In the A2 of the project I had to work with Handlebars since most of the team used it. It was a little hard to getting used to, coming from EJS. Since I was so used to using some JS in my EJS files. But after some digging in the documentation I found out that it was actually pretty easy to handle.

### pros Handlebars 

- Clean easy to read syntyax. 
- Reusable template partials.

### Cons Handlebars

- Not being able to use js
- Bit harder to understand when you already know JS.
