# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Frontend Mentor - Recipe page solution](#frontend-mentor---recipe-page-solution)
  - [Table of contents](#table-of-contents)
  - [Overview](#overview)
    - [Screenshot](#screenshot)
    - [Links](#links)
  - [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
    - [Continued development](#continued-development)
    - [AI Collaboration](#ai-collaboration)
  - [Author](#author)

## Overview

A recipe page with sections for ingredients, instructions, and nutrition.

### Screenshot

![Screenshot of the solution](./assets/images/screenshot.png)

### Links

- Solution URL: [GitHub Repository](https://github.com/kevinfern225-dot/4.-Pagina-de-recetas)
- Live Site URL: [Solution Website](https://kevinfern225-dot.github.io/4.-Pagina-de-recetas/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

In this project I learned:
- the semantics `table`, `strong` and `section` tags and `ol`, `ul` lists.

```html
<table>
    <tbody>
        <tr>
            <th scope="row">Calories</th> 
            <td>277kcal</td>
        </tr>
        <tr>
            <th scope="row">Carbs</th>
            <td>0g</td>
        </tr>
        <tr>
            <th scope="row">Protein</th>
            <td>20g</td>
        </tr>
        <tr>
            <th scope="row">Fat</th>
            <td>22g</td>
        </tr>
    </tbody>
</table>
```

```html
<section class="time">
    <h2>Preparation time</h2>
    <ul>
        <li><strong>Total:</strong> Approximately 10 minutes</li>
        <li><strong>Preparation:</strong> 5 minutes</li>
        <li><strong>Cooking:</strong> 5 minutes</li>
    </ul>
</section>
```

- Such as how to declare CSS variables.

```css
:root {
    --fondo-body: hsl(30, 54%, 90%);
    --fondo-card: hsl(0, 0%, 100%);
    --color-titles: hsl(14, 45%, 36%);
    --color-time: hsl(332, 51%, 32%);
    --fondo-time: hsl(330, 100%, 98%);
    --color-heading: hsl(24, 5%, 18%);
    --color-text: hsl(30, 10%, 34%);
    --color-hr: hsl(30, 18%, 87%);
}
```

### Continued development

For my future projects, I want to create more complex designs using CSS Flexbox, more about CSS Grid and responsive design using media queries, more about accesibility. Implement interactivity with JavaScript and other technologies.

### AI Collaboration

The artificial intelligence Gemini was used as a guide and tutor to address issues related to HTML semantic tags, accessibility techniques, responsive design using media queries, and error detection.

## Author

- GitHub - [kevinfern225-dot](https://github.com/kevinfern225-dot)
- Frontend Mentor - [@kevinfern225-dot](https://www.frontendmentor.io/profile/kevinfern225-dot)