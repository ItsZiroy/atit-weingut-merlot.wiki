As a CI Service https://www.travis-ci.com will be used in combination with a custom hosted [Sonarqube Community Instance](https://www.sonarsource.com/products/sonarqube/downloads/) for security checks.

## Setting up Sonar
You need to have a working sonarqube instance running. For that you can follow the [documentation](https://docs.sonarqube.org/latest/setup-and-upgrade/overview/) on their website.

After that login to the instance and follow the guide to create a new project from github:
<img width="1526" alt="Screenshot 2023-03-23 at 17 14 20" src="https://user-images.githubusercontent.com/44354000/227267729-3cea3827-3e79-487b-af12-3f49d6538bf0.png">

Then select integrate with other CI:
<img width="1527" alt="Screenshot 2023-03-23 at 17 14 37" src="https://user-images.githubusercontent.com/44354000/227267866-fff0a07c-68b0-4ca0-baf2-4311cece3bb0.png">

Generate a token and copy the three values from the maven command as described below:


<img width="1533" alt="Screenshot 2023-03-23 at 17 15 47" src="https://user-images.githubusercontent.com/44354000/227268074-7ae4bda6-a84d-4335-afe1-3182ad0d768d.png">

In order for the travis ci to run correctly, the following ENV variables have to be set up on the Travis website:

`SONAR_HOST=`

`SONAR_PROJECT_KEY=`

`SONAR_LOGIN=`

For that go to the settings of your repository on the travis website and add the variables:
<img width="1528" alt="Screenshot 2023-03-23 at 17 20 25" src="https://user-images.githubusercontent.com/44354000/227268860-cd79547f-2518-49d2-b9cf-b7d41ff68ca9.png">
<img width="1226" alt="Screenshot 2023-03-23 at 17 20 59" src="https://user-images.githubusercontent.com/44354000/227268865-189dcb62-ce87-43f1-872d-9dd4533dc0dc.png">

