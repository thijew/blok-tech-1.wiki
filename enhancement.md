# Progressive Enhancement

Progressive enhancement is a design strategy where you start with something that works and that you can enhance by adding features that make the website better and easier to use. 

## How I implemented progressive enhancement

I  implemented progressive enhancement in my reservation form in my project. The form will always work but with the use of progressive enhancement I made it more user friendly.

This is the form on my website:

![form](./images/form.png)

I use css to give the user information by coloring the border red or green. This is a form of progressive enhancement, the form would work fine without the css but makes it more user friendly. I also use JS for progressive enhancement;

For example here I check if the name consist of letters only, if the name field consist of only letters the user is allowed to post the form.

``` js
// Check name
nameInput.addEventListener('keyup', (event) => {
    const name = event.target.value;
    const alphabeticRegex = /^[A-Za-z\s]+$/;

    if (!alphabeticRegex.test(name)) {
        nameInput.setCustomValidity("Please enter letters only.");
    } else {
        nameInput.setCustomValidity("");
    }
});

```

![form2](./images/form2.png)

When you turn Javascript off the  user is still able to fill in the form, but with less user friendly validation. For example the date isn't set to todays date and the user is able to fill in numbers and letters in fields where it is not allowed.

I also use progressive enhancement in the admin page;

![weathercodes](./images/weather-api.png)

I use JS to turn the JSON weathercode into a weather icon. The page is perfectly usable without the JS but makes it a lot easier for the user to use.


### Conclusion

Progressive enhancement gives users the ability to always use the basic functionalities of a website and from the user experience will be improved. Users with more advanced browsers will have certain features while the website will still be usable for another user.
