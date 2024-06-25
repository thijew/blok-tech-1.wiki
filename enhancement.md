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
For the time options I wrote a script to show the user the available options, when javascript is disabled the fallback options will be shown. I did this by using the noscript tag.

``` html
          <fieldset class="formTime">
            <label for="time-input">Hoelaat wilt u de kip reserveren?</label>
            <select type="time"id="time-input" name="time" class="js-on">
            </select>
            <noscript>
              <select id="time-input-js-off" name="time" required>
                <option class="js-off" value="17:00">17:00</option>
                <option class="js-off" value="17:15">17:15</option>
                <option class="js-off" value="17:30">17:30</option>
                <option class="js-off" value="17:45">17:45</option>
                <option class="js-off" value="18:00">18:00</option>
                <option class="js-off" value="18:15">18:15</option>
                <option class="js-off" value="18:30">18:30</option>
                <option class="js-off" value="18:45">18:45</option>
                <option class="js-off" value="19:00">19:00</option>
                <option class="js-off" value="19:15">19:15</option>
                <option class="js-off" value="19:30">19:30</option>
                <option class="js-off" value="19:45">19:45</option>
                <option class="js-off" value="20:00">20:00</option>
              </select>
            </noscript>
          </fieldset>
```

I also use progressive enhancement in the admin page;

![weathercodes](./images/weather-api.png)

I use JS to turn the JSON weathercode into a weather icon. The page is perfectly usable without the JS but makes it a lot easier for the user to use.

``` js
// Get all the weather code icons
const weatherCode = document.querySelectorAll('#weatherCode')

// Loop through each weather code icon
weatherCode.forEach((icon) => {
    const weatherCodeIcon = parseInt(icon.textContent.trim())

    // Add an icon based on the weather code
    switch (weatherCodeIcon) {
        case 0:
            icon.innerHTML = '<img src="/images/wc-0.png" alt="Weather Icon">'
            break
                }
})
```

### Conclusion

Progressive enhancement gives users the ability to always use the basic functionalities of a website and from there, the user experience will be improved. Users with more advanced browsers will have certain features while the website will still be usable for users with less advanced browsers.
