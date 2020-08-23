Welcome to the OpenWeatherApiTests wiki!

# API test Strategy

This testing is mainly focused on different API test action

 * Validating the status code
 * Validation the response header
* Validating the performance
* Vaidation the Happy functional Path
* Validating the Neagtive Path

# Sourcecode
Source code is committed to the GitHub

# Framework Used:
* Pytest unit test framework is used for this project
* Robotframework was also considered,started but discontinued(realised the framework does not have any recent contribution)

# CI
* Jenknis Server is used, Artifacts for the Jenkins are found in the folder OpenWeatherApiTests/JenkinsArtifacts/
* Dependencies are added to the OpenWeatherApiTests/BatchFile/AllLibrary.bat batch file for building the project

# Dependencies
1. pip install requests
2. pip install jsonpath
3. pip install pytest
4. pip install allure-pytest
5. pip install configparser

# Reporting 
Allure Reporting was used, please find the Artifacts in the folder : OpenWeatherApiTests/SampleReports/

# Executing the Project
* Execute all the test with reporting : pytest --alluredir Reports -s
* Execute Negative test: pytest -s test_HappyPath.py
* Execute marker based: pytest -s -m Smoke : execute all the smoke marker


* Reporting
To execute run the Allure server
allure serve <json_folder_location>

