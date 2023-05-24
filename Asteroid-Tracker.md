Asteroid Tracker is an automated system built using AWS services and NASA's API to provide real-time data retrieval, storage, and visualization of asteroid information. This project leverages AWS Lambda, DynamoDB, S3, API Gateway, and EventBridge to create a seamless experience for tracking and monitoring asteroids, while the HTML page dynamically populates a table with the latest asteroid data.

![Asteroid Tracker Flow Chart](https://github.com/DM1ller/AsteroidTracker/assets/134555676/7a495e08-5484-473c-a94d-7f1306137343)

## What Programming Languages and AWS Services Were Used In This Project?
*AWS Lambda: Used to develop Python functions responsible for retrieving data from NASA's NeoWs API, storing it in DynamoDB, and handling API requests.
*DynamoDB: Served as a NoSQL database for storing asteroid information fetched from the NeoWs API, ensuring efficient data management and retrieval.
*Amazon EventBridge: Scheduled Lambda function invocation to automate regular updates of asteroid data in DynamoDB, maintaining up-to-date information.
*Amazon S3: Hosted the HTML page used to display the asteroid data, providing a scalable and reliable storage solution for static web content.
*Amazon API Gateway: Created an API endpoint to facilitate communication between the HTML page and the Lambda functions, enabling seamless retrieval of asteroid data.
*Boto3: Utilized the Boto3 library in the Python Lambda functions to interact with AWS services, such as DynamoDB, for data scanning, retrieval, and manipulation.
*NASA NeoWs API: Integrated the NeoWs API to fetch real-time data on near-Earth asteroids, enabling comprehensive and up-to-date information retrieval.
*HTML: Created an HTML page that dynamically populated a table with asteroid data fetched from the API, providing a user-friendly interface for data visualization.


## What is NASA's Asteroids NeoWs (Near Earth Object Web Service)?

Asteroids - NeoWs is a RESTful web service that provides comprehensive information on near-Earth asteroids. With NeoWs, users can easily search for asteroids based on their closest approach date to Earth, look up specific asteroids using NASA JPL small body IDs, and explore the vast dataset of asteroid information.

For more information on this open API visit: [https://api.nasa.gov/](https://api.nasa.gov/)