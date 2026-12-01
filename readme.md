URL Shortener:
URL Shortener application, gets a big URL as a input and assign a small generated unique code for that particular URL and saving both as key - value pairs in DB.
And when calling the shortener URL, it redirects to the main URL

Functional Requirements:

FR01 - Get Original URL M
FR02 - Generate Unique Short Code M
FR03 - Generate Short URL M
FR04 - Store the URL Mapping in DB M
FR05 - Accept Short URL M
FR06 - Redirect Short URL to Original URL M
FR07 - Handle Invalid Short Code M
FR08 - Maintain Expiry Dates O

Non-Functional Requirements:

NFR01 - Maintain Performance (At 95% of the URL's should be redirected within 100ms)
NFR02 - Maintain Availability (Atleast 99% application availability)
NFR03 - Maintain Scalability (I don't know about numbers in this scenario, tell me how can i guess for each application and to calculate it)
NFR04 - Maintain Security (No Client URL's should be compromised)
NFR05 - Reliability and Durability (The Short URL should be redirected and work perfectly and that too might have expiry date)

High Level Design:
1. Main Application - AWS lambda (Lambda is a serverless computing service, it runs only when it's triggered, so since this application is about redirecting url every time we call the short URL, it's better to host the application where we only have to pay for the times url being called, not like ec2 where we have run the service all the time)
2. DB Maintainance - Postgre Sql(I'm not well versed on the DB part whether to go for relational or non relation because as of now i don't have any context on nosql db's so for this time i go for Relational DB)
3. Request Handling - User will call the short url through browser and the requests will be traversed through AWS API-Gateway then to AWS Lambda
4. Lambda to Postgre - In the application will write a logic to connect through postgre using by connection string
5. 

Low Level Design:
1. Models:
    - User(
    id,
    name,
    email,
    password_hash,
    created_at
)
    - URL(
    id,
    user_id,
    original_url,
    short_code,
    created_at,
    expires_at
)
    - DB(connectionstring)
2. Functions:
    - login/register()
    - registerOriginalUrl()
    - generate_short_code()
    - create_short_url(original_url)
    - save_url_mapping(original_url, short_code)
    - get_original_url(short_code)
    - redirect_to_original_url(short_code)
