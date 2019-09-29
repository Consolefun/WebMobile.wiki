# Welcome to Web development-week 5 wiki!

1. **Steps I took to complete To Do List App:**
    1. In HTML. I Set item string to Angular ngModel, used click to call functions define in TypeScript-->
  <*input type="text" id="input" placeholder="Enter your task" [(ngModel)]="item"/>
  <*button class="add_item" (click)="submitNewItem()" > Add Item</button>
    2. I then set *ngFor loop to delete item in the array which also call the deleteItem() function.
    3. This is the app.appcomponent.ts. 
   ![image](https://user-images.githubusercontent.com/46702069/65382822-57746700-dcd2-11e9-8759-59723c9143a8.png)
   ![To Do List](https://user-images.githubusercontent.com/46702069/65381815-3570e980-dcbe-11e9-8357-0d34b5963cf3.png)
2. **Steps I took to complete Calculator App:**
    1. In HTML. I set Angular (Click) functions for every buttons on the calculator. I styled the buttons with css to amek it look like a calcualtor.
    2. In app.component.ts, I defined 3 functions which was called in html. pressKey(), getResult, adn clearScreen.
    3. pressKey() is to check for invalid input, such as operator enter before number or at the end of the expression. if pass then set value to the operands and operators.
    4. clearScreen() is to set the display back to blank screen. Reset to empty string.
    5. getResult() is to compare 2 operands and do the calculation with the correct operators.
    ![Calculator](https://user-images.githubusercontent.com/46702069/65381833-9c8e9e00-dcbe-11e9-9eec-94ca38a02531.png)
    
