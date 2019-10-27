# Welcome to Mobile Development Week 2 Wiki!

- **Steps I took to successfully complete Pizza Order app**
   - I created the layout for main activity in activity_main.xml file used androidx constraint layout

 ![image](https://user-images.githubusercontent.com/46702069/67627091-7b6c2080-f81b-11e9-992a-c80e79ab0c8e.png)
   - In MainActivity.java, I created variables that associated with buttons, textviews, and edittext in layout view.
   - I created 2 functions for increment and decrement pizza counts, when user click on the plus and minus button.
   - I then created a function to calculate the price of pizza and toppings.
   - I created a summary function to display all datas user enter in main activity,then Inside summary button click I created<br>
                - intent.putExtra("summary", orderSummary);<br>
                - intent.putExtra("username", userinput.getText().toString());<br>
                - intent.putExtra("summaryBody", orderSummaryMessage);<br>
to send data from MainActivity.java to SummaryActivity.java
   - Inside SummaryActivity.java I used bundle library to retrieve user's input data from main and display them in summary.XML
   - Lastly, I created 👍 <br>
   public void sendEmail(String userinput,String message){<br>
        Intent emailintent = new Intent(Intent.ACTION_SEND);<br>
        emailintent.putExtra(Intent.EXTRA_SUBJECT, userinput+"'s order");<br>
        emailintent.putExtra(Intent.EXTRA_EMAIL, new String[]{userinput+"@gmail.com"});<br>
        emailintent.putExtra(Intent.EXTRA_TEXT, message);<br>
        emailintent.setType("text/plain");<br>
        if(emailintent.resolveActivity(getPackageManager())!= null){<br>
            startActivity(emailintent);
        }
    }<br>
to send user's order to his or her email. This function is put under Order button click, when user click on order it will open his/ her's email with the order.

# All pages(this is not the final version)
# home page
![image](https://user-images.githubusercontent.com/46702069/67627091-7b6c2080-f81b-11e9-992a-c80e79ab0c8e.png)
# summary page
![image](https://user-images.githubusercontent.com/46702069/67627295-d3585680-f81e-11e9-95b9-28cfc53c674d.png)
# email page
![image](https://user-images.githubusercontent.com/46702069/67627305-174b5b80-f81f-11e9-864c-1eb33bfcb124.png)


# Thank you for visiting!
# This App was built by William Hoang
