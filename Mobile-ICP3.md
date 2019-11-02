# Welcome to Mobile Development Week-3

- **Steps i took to successfully complete Earthquake app**

  - First, I included the internet permission inside Manifest.xml file so I can use the API from USGS website.
  - Second, I created an empty url variable and set it url = new URL(request url)
  - Third, I created a new function called makeHttpRequest and implemented below function to read from url connection then set it equal to jsonresonponse empty string.

try{<br>
            // Setup url connection and set request method to get<br>
            urlConnection = (HttpURLConnection) url.openConnection();<br>
            urlConnection.setReadTimeout(10000);<br>
            urlConnection.setConnectTimeout(15000);<br>
            urlConnection.setRequestMethod("GET");<br>
            urlConnection.connect();<br>
            //Read from the Url Connection and store it as a string(jsonResponse)<br>
            if(urlConnection.getResponseCode() == 200){ // If respsonse code is successful, read the input<br>
                inputStream = urlConnection.getInputStream();<br>
                jsonResponse = readFromStream(inputStream);<br>

            }else{
                Log.e(LOG_TAG, "Error response code: "+ urlConnection.getResponseCode());
            }

        }catch (IOException e){
            Log.e(LOG_TAG, "Problem retrieving the earthquake Json data.", e);

 - Finally, inside Earthquakeactivity.java I created a new intent to view the earthquake URI.
# App Page
![App page](https://user-images.githubusercontent.com/46702069/68075903-36e10780-fd7c-11e9-8ab8-db67b96169f9.png)
# USGS display after click on particular earthquake event on list view
![image](https://user-images.githubusercontent.com/46702069/68077639-2721ed00-fd95-11e9-9c9e-7c98b86787fa.png)

# Thank you for visiting!