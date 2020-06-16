````**#![Android Json Parsing](C:\Users\kvaru\OneDrive\Desktop\logo.png) Android json parsing using kotlin and Retrofit **````
Android Networking 
In a nutshell, android networking or any networking works in the following way:
Request— Make an HTTP request to an URL (called as endpoint) with proper headers generally with Authorisation Key if required.
Response — The Request will return a response which can be error or success. In the case of success, the response will contain the contents of the endpoint (generally they are in JSON format)
Parse & Store — We will parse this JSON and get the required values and store them in our data class.
In Android, we use —
Okhttp — For creating an HTTP request with all the proper headers.
Retrofit — For making the request
Moshi / GSON — For parsing the JSON data
Kotlin Coroutines — For making non-blocking (main thread) network requests.
Picasso / Glide— For downloading an image from the internet and setting it into an ImageView.

