# Asteroid Tracker

Asteroid Tracker is an automated system built using AWS services and NASA's Asteroid -NeoWs API to provide real-time data retrieval, storage, and visualization of asteroid information. This project leverages AWS Lambda, DynamoDB, S3, API Gateway, and EventBridge to create a seamless experience for tracking and monitoring asteroids, while a HTML page dynamically populates a table with the latest asteroid data.

## What is NASA's Asteroids NeoWs (Near Earth Object Web Service)?

Asteroids - NeoWs is a RESTful web service that provides comprehensive information on near-Earth asteroids. With NeoWs, users can easily search for asteroids based on their closest approach date to Earth, look up specific asteroids using NASA JPL small body IDs, and explore the vast dataset of asteroid information.

For more information on this open API visit: [https://api.nasa.gov/](https://api.nasa.gov/)

## What AWS Services Were Used In This Project
![Asteroid Tracker Flow Chart](https://github.com/DM1ller/AsteroidTracker/assets/134555676/7a495e08-5484-473c-a94d-7f1306137343)

* **AWS Lambda:** Used to develop Python functions responsible for retrieving data from NASA's NeoWs API, storing it in DynamoDB, and handling API requests.
* **DynamoDB:** Served as a NoSQL database for storing asteroid information fetched from the NeoWs API, ensuring efficient data management and retrieval.
* **Amazon EventBridge:** Scheduled Lambda function invocation to automate regular updates of asteroid data in DynamoDB, maintaining up-to-date information.
* **Amazon S3:** Hosted the HTML page used to display the asteroid data.
* **Amazon API Gateway:** Created an API endpoint to facilitate communication between the HTML page and the Lambda functions, enabling seamless retrieval of asteroid data.
* **Boto3:** Utilized the Boto3 library in the Python Lambda functions to interact with AWS services, such as DynamoDB, for data scanning, retrieval, and manipulation.

## Project Goal

Motivated by my AWS Certified Cloud Practitioner certification, I embarked on this project to gain hands-on experience and practical proficiency in utilizing various AWS services. I aimed to apply the knowledge acquired during my certification and showcase my ability to leverage AWS services effectively. This allowed me to go beyond theoretical understanding and actually produce a tangible outcome, accomplishing a specific task. By having the opportunity to work on this hands-on project, it has greatly motivated and excited me to further explore AWS services and functions, fueling my passion to continue creating new automation ideas using AWS. I am eager to delve deeper into the capabilities of AWS and uncover more innovative ways to leverage its services for future projects.

## Future Updates
With the automated data retrieval and storage in place, I am excited to implement more utility to the project. One of the planned features is to allow website visitors to claim asteroids by assigning their names, adding a fun interactive element to the stored data. Additionally, I would like to improve the CSS styling of the page.