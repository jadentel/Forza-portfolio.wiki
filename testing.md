# Testing Introduction

## Introduction

Testing is a fundamental aspect of our development process, essential for guaranteeing the quality and robustness of our software. This documentation provides an insight into our testing methodologies, focusing on both backend component testing and the accessibility of our application. For backend testing, we employ pytest to rigorously evaluate our API functionalities. Moreover, Test Driven Development (TDD) is a core practice within our project, ensuring that we have a clear understanding of the expected outcomes of our APIs. As for accessibility testing, we utilize the WAVE accessibility evaluation tool to verify adherence to WCAG guidelines, ensuring that every webpage meets the standards of accessibility.

## Pytest Testing Frameworks

### Pytest

We have chosen pytest for testing due to its simplicity and scalability, which make it an excellent choice for both small and large projects. Pytest allows us to write concise and maintainable tests for both our backend services and frontend interfaces.

### Testing Setup

Pytest should already be installed from the docker container however it could be manually installed if you are in your individual local python environment with the following command:

```
pip install pytest
```

### Testing Configuration

To ensure the database is properly setup initially make sure app.db is deleted and run the following command:

```
export FLASK_APP=run.py
flask db init
flask db migrate -m "initialize database"
flask db upgrade
```

### Testing Evidence

Our tests are organized under the tests directory located in (server/app/tests/api). This directory is subdivided into api test containing specific tests to their api calls. We have a testing database that contains data that is required for testing purposes located in data.py. We have made tests for all the api required in the project.

- test_00_auth.py --> login/register testing
- test_01_user.py --> User friend management and basic user get id
- test_02_gpx.py --> Getting/ uploading/ returning GPX string
- test_03_plan.py --> Create / delete plans
- test_04_subscription.py --> User subscribe / unsubscribe plan
- test_05_admin.py --> Getting necessary admin info

Pytest will execute all the test written in the scripts and make an appropriate API call and compare the returned result with the API Specification. The API Specification were written first and the tests are built upon it to ensure a clear return output depending on the scenario

### Running the test evidence

Once the db is up and running, we can run all test with the following command in the server directory"
**Windows/Mac/Linux**
```
pytest
```

However we have a bash script that is able to run the test inside the docker container
**Macs/Linux**
```
./run_tests.bash
```

Here is what the testing should return if all tests passed.

[[testing/testing-proof.png]]

### Troubleshooting

**Common Issues**

- Dependency errors: Ensure all dependencies are installed as per the projects requirements
- Enviroment misconfiguration: Ensure that a python enviroment consist of all enviroment variables and are set correctly as descirbed in the configuration section.

## WAVE Testing

### WAVE 

"WAVE® is a suite of evaluation tools that helps authors make their web content more accessible to individuals with disabilities. WAVE can identify many accessibility and Web Content Accessibility Guideline (WCAG) errors, but also facilitates human evaluation of web content." (WAVE, 2024).

### Testing Setup

To assess the accessibility of our website, we utilized the WAVE chrome extension, conducting thorough manual checks on each webpage.

[[testing/wave-testing.png]]

The WAVE extension provides a user-friendly interface for analyzing the HTML of the webpage, scanning for accessibility compliance to ensure inclusively for all users.

### Testing Evidence

It's worth noting that while WAVE is a valuable tool, it may occasionally yield false positives, indicating accessibility issues that don't actually exist.

[[testing/testing-proof-2.png]]

In the example above, WAVE flags accessibility errors such as missing labels for input fields or empty buttons and links. However, upon closer inspection, these errors appear to be inaccuracies. For instance, the input text box flagged for a missing label actually contains the label inside the text box. Similarly, the labels for select buttons are positioned correctly above them, yet WAVE fails to recognize them.