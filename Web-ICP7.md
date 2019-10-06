# Welcome to Web Development-week 7 Wiki!

# To run this application enter (npm run start) in the command prompt and the url for this web page is http://localhost:3000
- **Steps i took to successfully complete library Books into MongoDB database System application:**
   - First, Inside book.js under routes folder. I implemented two functions for updating book information base on id and delete the book base on id.
![book.js](https://user-images.githubusercontent.com/46702069/66262543-16875280-e7a8-11e9-9e04-dfcd47e3449c.png)
   - Second, In book-edit.component.ts I set a formbuilder group for all the fields with validators being set for each of them
![Form builder](https://user-images.githubusercontent.com/46702069/66262682-9f06f280-e7aa-11e9-8ee8-82ce036f38f3.png)
   - third, in the same book-edit component i create a getbook method that will take in an id of the book that will be edit
![image](https://user-images.githubusercontent.com/46702069/66262698-f5743100-e7aa-11e9-9ca0-f9467702ecd3.png)
   - Fourth, I created onformsubmit so the form will update book details after user update the form and another function called bookdetails that will navigate back to detail page if user click top left button.
![image](https://user-images.githubusercontent.com/46702069/66262707-2eaca100-e7ab-11e9-9456-b14213de201e.png)
   - Lastly, I setup the book-edit.component.html similar to html of book-create.components.html, but the only different is that the top left button navigate to book detail instead of the home page.
![image](https://user-images.githubusercontent.com/46702069/66262721-d2964c80-e7ab-11e9-9609-bf39b469c9d2.png)

# Thank you for visiting!
# This App was built by William Hoang
