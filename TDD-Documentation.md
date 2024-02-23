# TDD(Test Driven Development)
Test Driven Development is an approach in which we build a test first, then fail the test and finally refactor our code to pass the test.
![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/c42860a3-718d-4fc2-b023-0a4658975657)

As the name suggests, we should first add the test before adding the functionality in our code. Now our target is to make the test pass by adding new code to our program. So we refactor our code to pass the written test. This uses the following process –
* Write a failing unit test
* Make the unit test pass
* Repeat

TDD promotes a design-first approach to development. By thinking through requirements and writing corresponding tests beforehand, you naturally gravitate toward more modular, maintainable, and loosely coupled code. This approach reduces the likelihood of writing monolithic and tightly integrated components.
## Test Driven Development (TDD) with Pytest
Here we exploring the Test-driven development approach with Python. Python official interpreter comes with the unit test module. While the unittest library is feature-rich and effective at its task, we'll be using pytest as our weapon.

Pytest is one of the most popular frameworks for testing python code. There are many advantages that make people enjoy using Pytest. Definitely, one of them is the ease of use, among extra plugins and very well-written documentation. Pytest supports unit tests and allows you to write simple scalable test sets. Moreover, Pytest lets programmers use fixtures, parametrization, and gives an opportunity to skip selected tests during execution.

## Getting Started with Pytest

* Installation of pyTest:
 
![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/42ee8f44-ea40-487a-9f40-be35b238feed)

![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/ed4c388b-1b22-4e49-8abd-a45ceb4905e1)

* In root directory (where manage.py is located), create a file named pytest.ini.

![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/7c79f01f-9f00-49a9-908d-4b741d18c838)

 * Create a tests folder in the app folder.
 
![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/c4472b60-5b03-4504-a708-bf24c09d4bf0)

* Now in tests directory, create a file named test_models.py to write tests for models:
![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/a8f81bce-9910-4ee7-a5db-f3eb04568f59) 
![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/97738e54-eeca-493f-9d43-bff55abfb66a)

* Now create necessary models for Patient in models.py:
![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/a21c63f1-78cb-4a36-bdd6-8c596fb269a3)

* Now in tests directory, create a file named test_admin.py to write tests for admin:
![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/e040cc10-b788-4883-b291-c0768bf440fe)

* Now create necessary models for Patient in admin.py:
![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/2002755e-297b-449b-a8be-51316d57aa1f)

* Now in tests directory, create a file named test_forms.py to write tests for form:
![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/a30347d3-e62b-48ff-9790-efd86ff6c8c7) 
![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/05cd9946-7a39-4cdf-967f-21a10ec1416d)

* Now create necessary models for Patient in forms.py:
![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/afdaf7dd-0684-4ef7-8989-5ee7b1644c02)

* Now in tests directory, create a file named test_views.py to write tests for views:
![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/c5af5499-865e-4f3a-83e2-556b845b401c)
![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/9396f4c6-42c3-4604-bd90-c77efea35c81)

* Now create necessary models for Patient in views.py:
![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/46284751-b3df-4fb2-9b6e-5c5041ad1b6e)

Fix the error for this failed test case if any found and run again.

## To Generate Coverage Report:
* Write the command in terminal:
![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/dfc5ef1d-899b-4b70-a63c-e9d2469546ea)
![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/c059d778-3402-47f8-bd6b-75d67ed04c80)
![image](https://github.com/Tama-Shil/SQA-Project/assets/51587530/2ec7ae61-5695-42b7-9c17-93f60bac2e27)

## References:
1. https://www.xenonstack.com/blog/test-driven-development-python#:~:text=TDD%20is%20nothing%20but%20the,write%20a%20test%20for%20that.
1. https://stackabuse.com/test-driven-development-with-pytest/


