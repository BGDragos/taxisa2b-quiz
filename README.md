![TaxisA2B](/assets/images/taxisa2b.jpg)

# TaxisA2B Quiz

![Favicon](/assets/images/fav.png)
- The logo is easy to recognise if you are looking for a taxi, and the favicon stays visible no matter how many tabs are open.
- I made the favicon from our logo, with a little help from [W3Schools](https://www.w3schools.com/), so the <b>TaxisA2B Quiz</b> is easy to spot.

Established in 2018 by me, the owner and the person registered at the CRO (654230). I built this small quiz for fun. The idea is to get our clients to look more closely at the trip.
I, the owner of TaxisA2B, used photos taken from <b>Google Maps</b>.

![Responsive mockup](assets/images/mockup.png)

## TaxisA2B home page

This <u><i><b>taxi quiz</b></i></u> is for amusement, and to see whether our clients were listening when the driver explained the sights along the tour.

### <ins>Header</ins>

- __Title, which also refreshes the page__

  - On the left is the title <h1>TaxisA2B Quiz</h1>. Clicking it reloads the game, so you can try to beat your score.

  - The company name, TaxisA2B, sits with a small icon from [Font Awesome](https://fontawesome.com/icons).

![Header](assets/images/taxisa2bquiz.png)

### <ins>The quiz</ins>

#### <ins>Check your tour</ins>

  - This is the <i>game area</i>. It shows a photo and four answers. The questions are about well-known places in <b>Dublin</b>.
  - There are 10 questions.
  - Each answer changes the colour of the <b>game area</b>: red for a wrong answer, green for a right one.
  - Under the <b>game area</b> you can see how many answers were right and how many were wrong.
  - After each answer, an alert says whether it was right or wrong.

![Quiz](assets/images/game.png)

### <ins>Footer</ins>

  - The footer has links to the TaxisA2B social pages. Each link opens in a new tab.

  - The links are shown large, and they are the real ones.

  - The footer matches the other TaxisA2B pages.

![Footer](assets/images/footer.png)

### This quiz page in Lighthouse

  - I tested the page in Lighthouse before uploading everything.
  - I fixed the errors that came up, using the developer tools.
  - For a small quiz, I was happy with the result.

![Lighthouse](assets/images/lighthouse.png)

## Features left to add

- Sounds for right and wrong answers.
- A button that offers a booking when the game ends.
- More ways to play, such as a short description before the buttons appear.
- Music the player can choose during the game.

## Credits

- I started this project on 05/11/2022 and spent many hours on it. It is small, and for a professional it is basic, but I like how it responds, and I managed about 90% of what I had planned before I started.
- I reused the header and footer from my first project, which was also my own work. I kept the same style so that, by the end of the course, I would have one working <i>full project</i>.
- I started learning to code after I enrolled with <b>Code Institute</b>. This is my second project. I wrote most of it from scratch, after research, and I used some patterns from the training.
- I watched YouTube to understand the syntax, and I still need to go back over the JavaScript section.
- On 09/11/2022 I wrote this <i>README.md</i>, and I was proud of the work.

### Content

- I know the work can still be improved. I watched the mentor videos again, and I want to understand more.
- I only copied and pasted the helpful pieces listed below.
- I copied some functions from the JavaScript lessons at <b>[Code Institute](https://codeinstitute.net/)</b>.

    - [Font Awesome](https://fontawesome.com/icons)
    - [Code Institute](https://codeinstitute.net/)
    - [Google Fonts](https://fonts.google.com/)
    - [Am I Responsive](https://ui.dev/amiresponsive)
    - [YouTube](https://www.youtube.com/watch?v=1yS-JV4fWqY)
    - [TaxisA2B project](https://bgdragos.github.io/taxisa2b/). I built that site as well, and I reused some of the header and footer code.

 - I used the links below to understand how the code works:

    - [W3Schools](https://www.w3schools.com/)
    - [JSHint](https://jshint.com/)

  - Most of the ideas came from [Code Institute](https://codeinstitute.net/) and <b><i>W3Schools</i></b>. I changed them and gave them a different meaning.

### Media

  - While I was building the quiz I had trouble getting each photo to work, and getting the JavaScript to respond to those photos. I am happier with how it looks now.

  - The photos in this <i>TaxisA2B Quiz</i> are screenshots I took in <b><i>Google Maps</i></b>.

  - The template for this <i>README.md</i> belongs to [Code Institute](https://codeinstitute.net/). I am using it only to present the project, and I changed the words for learning.
  - I wrote the text myself. I did not copy it from somewhere else.

### <i>Validator testing</i>

- HTML
  - I found small errors: mistyped words, too many opening tags, or a tag I forgot to close. [W3C validator](https://validator.w3.org/nu/?doc=https%3A%2F%2Fbgdragos.github.io%2Ftaxisa2b-quiz%2F)

  - After another look I fixed them, and the scores are above 90%.

  ![W3C HTML](assets/images/w3chtml.png)

- CSS
  - I found small errors, including rules written twice for an <b>id</b> or a <b>class</b>, and tags I forgot to close. [(Jigsaw) validator](https://jigsaw.w3.org/css-validator/validator?uri=https%3A%2F%2Fbgdragos.github.io%2Ftaxisa2b-quiz%2F&profile=css3svg&usermedium=all&warning=1&vextwarning=&lang=en)

  - After another look, the CSS file no longer shows those errors.

  ![W3C CSS](assets/images/w3ccss.png)

- JavaScript
  - JSHint found small mistakes, such as a forgotten function call or a mistyped character. [(JSHint)](https://jshint.com/)

  - I fixed the ones that were stopping the quiz. The last question used to throw <i>Cannot read properties of undefined (reading 'image')</i> because the code kept going after the questions had run out. That stop is now in place, so the quiz ends on the score instead of crashing.


### <i>Bugs</i>

- The quiz used to crash on the last answer. That is fixed: you get your score, and you can play again or see the thank-you message.
- A stylesheet rule for screens wider than 320px was overriding the desktop layout, so the game area looked like the phone layout on a large screen. That rule is gone.
- The rest of the game runs as it did in the [Code Institute](https://codeinstitute.net/) course.

## Testing

- I used Lighthouse in the browser DevTools and fixed how the page looked at different sizes.

- HTML was checked with the Markup Validation Service.

- CSS was checked with the CSS Validation Service.

- JSHint caught some mistyped syntax.

- To see the changes in <b>Gitpod</b>, I used the server from the [Code Institute](https://codeinstitute.net/) course: <i>python3 -m http.server</i>.

## Deployment

- When the project was finished I followed a few simple steps:
  - I added each new or changed page to git (<b>git add .</b>)
  - I committed the update with a short message (<b>git commit -m "...relevant message..."</b>)
  - I pushed the work to <i>GitHub</i> (<b>git push</b>)
  - Once the site was on <i>GitHub</i>:
       - Open the repository
       - Go to the project you just pushed
       - Choose <i>Settings > Pages > Source > Build and deployment</i>
       - Under <i>Build and deployment</i>, choose <i>Deploy from a branch</i>
       - Choose <i>main</i> (that is the only branch I have) and <i>/root</i>, then save
       - Wait a few minutes for the page to be created, then submit the project.
