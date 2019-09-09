# Welcome to Web development-week3 wiki!

1. **Steps I took to create Rock, Paper and Scissors game:**
   1. I Created the UI of the Website used HTML and CSS.
   2. Inside HTML, I created section with class game in the body which contain the whole entire game UI
   3. Inside first div with class score. it contains player and computer score at the top of the page.
   4. In the second div. i have the actual match which contain player-hand and computer-hand which is the image.
   5. Then a class options that contains all the buttons for rock, paper and scissors.
   6. Inside CSS Style sheet. i moved items around the page to fit my needs.
   7. Inside JavaScript. I created a game function which wrap the match, update scores and compare player and computer hands inside.
   8. For the match function, I set a variable for class options that associated with all the buttons and 2 variables for 2 images that I used for computer and player.
   9. I set event listener so whenever player click the button. It will associated the button with the correct image. Same goes for the computer which generate random number from 0 - 2 with associated images.
   10. i then created a function to update the score and another one to compare computer hands and player hands.
   11. Here is the final result:
   ![Click to open Rock! Paper! Scissor!](https://user-images.githubusercontent.com/46702069/64483789-5c172680-d1ce-11e9-8f72-7d5ba1cf808a.png)
2. **Steps i took to complete RWD_Task used Bootstrap:**
   1. First I used this Bootstrap link to make the webpage responsive with all devices:
      * <(text)meta name="viewport" content="width=device-width, initial-scale=1.0">
   2. These two links to use Bootstrap library: 
      * <(text)link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css" integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T" crossorigin="anonymous">
      * <(text)script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js" integrity="sha384-JjSmVgyd0p3pXB1rRibZUAYoIIy6OrQ6VrjIEaFf/nJGzIxFDsf4x0xIM+B07jRM" crossorigin="anonymous"></script
   3. From there I created a div named a class grid_container which container all images inside.
   4. I then created multiple div named "row" and used a Bootstrap library class="col-sm-11" to align images and "text-center" to align text to the middle of image, etc. to my liking.
   5. Here is the final result:
    ![Click to open RWD_Task](https://user-images.githubusercontent.com/46702069/64483828-07c07680-d1cf-11e9-8b05-63c24e4032e2.png)
   6. Here is the responsive image for all devices:
    ![Click to see responsive image](https://user-images.githubusercontent.com/46702069/64483857-9d5c0600-d1cf-11e9-87eb-6a1f5b5cfdde.png)
    
   