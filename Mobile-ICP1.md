# Welcome to Mobile Development Week 1 Wiki!
- **Steps I took to successfully complete Android Studio**
   - First, I created an empty project on Android Studio, then created an empty activity for homepage(Java and XML files included).
   - Second, inside activity_main.XML file I created the layout for the login page, then in main.java created variables that associated with the ids inside the layout
   - third, inside main.java file I created a validate() function which check for invalid passwords and also set one password for admin user and set a login button when user click it will navigate to the homepage.

public class MainActivity extends AppCompatActivity {<br>
    //Set variables for buttons and views<br>
    private EditText usernameText;<br>
    private EditText passwordText;<br>
    private TextView errorText;<br>
    private Button Login;<br>
    private boolean validationCheck = false;<br>

    @Override
    protected void onCreate(Bundle savedInstanceState) {


        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        usernameText = (EditText) findViewById(R.id.username);
        passwordText = (EditText) findViewById(R.id.password);
        errorText = (TextView) findViewById(R.id.error);
        Login = (Button) findViewById(R.id.login);

        // Set up login to navigate from login to homepage
        Login.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Validate(usernameText.getText().toString(), passwordText.getText().toString());
            }
        });


    }

    private void Validate(String username, String password){
        //Verify if the username and password are not empty and setup a username and password
        if(!username.isEmpty() && !password.isEmpty()){
            if(username.equals("Chicken") && password.equals("Strip")){
                validationCheck = true;

            }

        }
        //check for validations from user inputs
        if(!validationCheck){
            errorText.setText("Must enter a valid username and password");
        }
        else{
            Intent intent = new Intent(MainActivity.this, Home.class);
            startActivity(intent);
        }
    }
    - Finally, I created a layout for homepage and inside Home.java I set the logout button to navigate back to the login page.
# Login page
![Login Page](https://user-images.githubusercontent.com/46702069/66969272-9afe8e80-f04e-11e9-85b4-041b676c0efa.png)
# Home page
![Home Page](https://user-images.githubusercontent.com/46702069/66969341-c1bcc500-f04e-11e9-9be2-5f4d5469629a.png)

# Thank you for visiting!
# This App was built by William Hoang

