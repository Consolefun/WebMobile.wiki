# Welcome to Web Development-Week 6 Wiki!

 - **Steps I took to successfully complete Find Recipes and Restaurants application:**
   - Created 2 empty list recipeList = [] and venueList = [] under search-recipe folder -> search-recipe-compnent.ts
   - Created constructor(private _http: HttpClient) {
  } used for calling HttpClient request.
   - To access Edaname API to get recipe's data I get the httpclient request then read in datas and push them into recipeList. Then set names, url and image correspond to variables that I defined in HTML file.
   ![image](https://user-images.githubusercontent.com/46702069/65824343-ff3ae900-e22c-11e9-92cf-2827e352f971.png)
   - To access FourSquare API to get venues's data I get the httpclient request then read in datas and push them into venueList. Then set names of food and location of nearby restaurant correspond to variables I defined in HTML file.
   ![image](https://user-images.githubusercontent.com/46702069/65824422-702ed080-e22e-11e9-8422-1e833522a603.png)
 - **I will continue improving this app, so make sure to come back and check again in the near future for new features!**
# Home Page
![Home Page](https://user-images.githubusercontent.com/46702069/65824094-2e9b2700-e228-11e9-84db-b929cb39316b.png)
# Search Recipe & Restaurant page
![Search Recipe & Restaurant Page](https://user-images.githubusercontent.com/46702069/65823971-cfd4ae00-e225-11e9-94b4-98d7d1394079.png)
# Contact Page
![Contact Page](https://user-images.githubusercontent.com/46702069/65824110-63a77980-e228-11e9-9e2d-03952a5c55da.png)

# Thank you for visiting!
# This App was built by William Hoang




