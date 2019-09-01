# Welcome to the WebDevelopment-week2 wiki!

1. **Steps I took to complete HTML task:**
   1. I created an index.html file with Webstorm.
   2. I then create a  header and put it in the middle use inline style css - 
       h1{
          color:purple;
        text-align: center;
         }
   3. I then create a header 2 under an unordered list for all the characters images
   4. I then upload the images and used inline style css to reposition all images and texts under them and used a class img_text - 
       .img_text{
          text-align: center;
          width: 200px;
          float: left;
          margin-right: 1%;
                }
    5. I then created a summary about the anime wrapped in an order list. words in the summary contain multiple inline elements
    6. I created an MP4 video inside html file with the control
       <*video controls>
               <*source src = "Crazy Frog - Axel F.mp4" type = "video/mp4">
           </video*>
    7. index.html is located inside Index folder in Web_ICP2 folder and this is the final product.
      
       * ![index_demonslayer_top](https://user-images.githubusercontent.com/46702069/64070931-70d64600-cc33-11e9-8aa2-e0415a690035.png)
       * ![index_demonslayer_bottom](https://user-images.githubusercontent.com/46702069/64070911-45ebf200-cc33-11e9-8397-4dfd442f74e5.png)
2. **Steps I took to complete the CSS task:**
   1. I created a new project and copy the google page index file and style CSS file from in class folder over into my Webstorm folder.
   2. I added two images one is the bell icon and the other is my profile picture under the unordered list with nav-bar id then resize them using following CSS code
      * .image-cropper{
          width: 50px;
          height: 50px;
          position: relative;
          overflow: hidden;
          border-radius: 50%;
        }
      * .profile-pic{
          display: inline;
          margin-left: -40%; /* center the image*/
          height: 90%;
          width: auto;
        }
   3. Finally, I used inline CSS style to move all the images tabs under the google search bar and style them on the same line as the img src.
   4. Here is the final result:
      * ![google_page](https://user-images.githubusercontent.com/46702069/64072026-0fbb6c00-cc4d-11e9-9189-7b570f297dee.png)
   5. For the grid box (part 3 of CSS task). I used grid_container class that I created in HTML and used inline css style to reposition the grid box on index.html page. 
      * .grid_container{
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        justify-content: space-evenly;
        position: absolute;
        left: 800px;
        bottom: 80px;
    }
      * .grid_container > div{
        width: 70px;
        height: 70px;
        margin: 8px;
    }
   6. The grid box image: 
      * ![grid_box](https://user-images.githubusercontent.com/46702069/64072071-43e35c80-cc4e-11e9-82a2-6ecb53999422.png)

# This was created by William Hoang


