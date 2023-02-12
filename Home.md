![image](https://user-images.githubusercontent.com/69865283/217696124-895fadca-3d2e-425c-9a8b-6cfb36ce3c7d.png)

```
pip install robotframework

pip install --upgrade roboframework-seleniumlibrary
```

File extension should be **.robot**

It is mainly the acceptance testing framework. It only has the business keywords not the actual implementation of the code.

# Sections in Robot file

![image](https://user-images.githubusercontent.com/69865283/217698449-a08e258d-cfbe-4a94-811a-4a9708d7e609.png)

Example

![image](https://user-images.githubusercontent.com/69865283/217698699-9158e100-028f-4fe1-b308-b6507fe3bd07.png)

![image](https://user-images.githubusercontent.com/69865283/217698910-29e4cd15-c3ef-4526-903d-bf70a8660053.png)

# Links

[User Guide](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html)

[All libraries for the Robot Framework](https://robotframework.org/#resources)

[Robot Framework selenium library](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html)

[Builtin Libraries](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html)

[Standard libraries](https://robotframework.org/robotframework/)


![image](https://user-images.githubusercontent.com/69865283/217706684-ef6d3be4-2e36-4698-9fbd-4eb485614274.png)

![image](https://user-images.githubusercontent.com/69865283/217706787-ebe289aa-b119-4dd5-9ba8-ad5e191dcee5.png)

![image](https://user-images.githubusercontent.com/69865283/217706831-d3b31c33-02da-4213-9781-15dab7243966.png)

![image](https://user-images.githubusercontent.com/69865283/217706873-6bb579c7-1676-4732-a7f3-689288aafa5f.png)

# Sample code

```robot
*** Settings ***
Documentation   To validate the Login form
Library     SeleniumLibrary
Test Teardown   Close Browser 
# this will happen for every testcase in the testcase section. 
# Also we have 'Test Setup' keyword to add in the settings section used as the test setup for every testcase.


*** Variables ***
${Error_Message_Login}      css:.alert-danger


*** Test Cases ***
Validate UnSuccesful Login
    open the browser with the Mortgage payment url
    Fill the login Form
    wait until it checks and display error message
    verify error message is correct

*** Keywords ***
open the browser with the Mortgage payment url
    Create Webdriver    Chrome  executable_path=/Users/rahulshetty/Documents/chromedriver
    Go To   https://rahulshettyacademy.com/loginpagePractise/

Fill the login Form
    Input Text          id:username     rahulshettyacademy
    Input Password      id:password     12345678
    Click Button        signInBtn

wait until it checks and display error message
    Wait Until Element Is Visible       ${Error_Message_Login}

verify error message is correct
   ${result}=   Get Text    ${Error_Message_Login}
   Should Be Equal As Strings     ${result}     Incorrect username/password.
   Element Text Should Be       ${Error_Message_Login}      Incorrect username/password.
```

## arguments for the keywords

```robot

*** Settings ***
Documentation   To validate the Login form
Library     SeleniumLibrary
Library     Collections


*** Test Cases ***
Validate Cards display in the Shopping Page
    Fill the login Form     ${user_name}    ${valid_password}

*** Keywords ***

Fill the login Form
    [arguments]     ${username}     ${password}
    Input Text          id:username     ${username}
    Input Password      id:password     ${password}
    Click Button        signInBtn
```
## Test Template

```robot
*** Settings ***
Documentation   To validate the Login form
Library     SeleniumLibrary
Test Teardown   Close Browser
Test Template   Validate UnSuccesful Login
# 'Validate UnSuccesful Login' should be defined in the Keywords and the Testcase section has data in the format of rows and columns.
# Column header acts as the variable name

*** Variables ***
${Error_Message_Login}      css:.alert-danger


# need to give in this format. consider this as a row column.
# testcase name         variablename    variablename
# name1                 v1              v2
# this data will be run against the 'Test Template' defined in the keyword section
*** Test Cases ***      username        password
Invalid username        dsahed          learning
Invalid password        rahulshetty     ploudfg
special characters      @#$             learning


*** Keywords ***
Validate UnSuccesful Login
    [Arguments]     ${username}     ${password}
    open the browser with the Mortgage payment url
    Fill the login Form    ${username}      ${password}
    wait until it checks and display error message
    verify error message is correct

open the browser with the Mortgage payment url
    Create Webdriver    Chrome  executable_path=/Users/rahulshetty/Documents/chromedriver
    Go To   https://rahulshettyacademy.com/loginpagePractise/

Fill the login Form
    [arguments]     ${username}     ${password}
    Input Text          id:username     ${username}
    Input Password      id:password     ${password}
    Click Button        signInBtn

wait until it checks and display error message
    Wait Until Element Is Visible       ${Error_Message_Login}

verify error message is correct
   ${result}=   Get Text    ${Error_Message_Login}
   Should Be Equal As Strings     ${result}     Incorrect username/password.
   Element Text Should Be       ${Error_Message_Login}      Incorrect username/password.
```

### Test template - data from external file

```robot
*** Settings ***
Documentation   To validate the Login form
Library     SeleniumLibrary
Library     DataDriver      file=resources/data.csv     encoding=utf_8
Test Teardown   Close Browser
Test Template   Validate UnSuccesful Login


*** Variables ***
${Error_Message_Login}      css:.alert-danger


# certain rules to load the data from extral file
# Testcase section need to have the default value for all the variables (incase failed to load the external file default value will be used)
# In the csv file the coulmn header needs to be in the format of
# *** Test Cases ***,${variable1},${variable2}
# make sure not to have any trailing or leading spaces
# And the values for the *** Test Cases *** column is optional, if not provided the testcase name from the *** Test Cases *** section of robot file will be used


*** Test Cases ***
Login with user ${username} and password ${password}        xyc     123456


*** Keywords ***
Validate UnSuccesful Login
    [Arguments]     ${username}     ${password}
    open the browser with the Mortgage payment url
    Fill the login Form    ${username}      ${password}
    wait until it checks and display error message
    verify error message is correct

open the browser with the Mortgage payment url
    Create Webdriver    Chrome  executable_path=/Users/rahulshetty/Documents/chromedriver
    Go To   https://rahulshettyacademy.com/loginpagePractise/

Fill the login Form
    [arguments]     ${username}     ${password}
    Input Text          id:username     ${username}
    Input Password      id:password     ${password}
    Click Button        signInBtn

wait until it checks and display error message
    Wait Until Element Is Visible       ${Error_Message_Login}

verify error message is correct
   ${result}=   Get Text    ${Error_Message_Login}
   Should Be Equal As Strings     ${result}     Incorrect username/password.
   Element Text Should Be       ${Error_Message_Login}      Incorrect username/password.
```

resources/data.csv

![image](https://user-images.githubusercontent.com/69865283/218299766-07294e97-04de-4da8-bc03-41ed52d21427.png)

## import another robot file

```robot
*** Settings ***
Resource        ../PO/Generic.robot
# Resource        <filepath>
```

# RequestLibrary

```robot
*** Settings ***
Library       Collections
Library       RequestsLibrary

*** Variables ***
${base_url}         https://rahulshettyacademy.com
${book_id}
${book_name}        RobotFramework

*** Test Cases ***
Play around with Dictinoary
    [Tags]      API
    &{data}=    Create Dictionary      name=rahulshetty     course=robot       website=rahulshettyacademy.com
    log     ${data}
    Dictionary Should Contain Key     ${data}     name
    log     ${data}[name]
    ${url}=     Get From Dictionary     ${data}     website
    log   ${url}


Add Book into Library DataBase
        [Tags]      API
      &{req_body}=  Create Dictionary    name=${book_name}        isbn=947303     aisle=324534        author=rahulshetty
       ${response}=     POST        ${base_url}/Library/Addbook.php     json=${req_body}    expected_status=200
        log      ${response.json()}
        Dictionary Should Contain Key     ${response.json()}     ID
         ${book_id}=    Get From Dictionary     ${response.json()}    ID
         Set Global Variable    ${book_id}
         log  ${book_id}
         Should be equal as Strings     successfully added      ${response.json()}[Msg]
         status should be       200     ${response}

Get the Book Details which got added
       [Tags]      API
      ${get_response}=   GET     ${base_url}/Library/GetBook.php     params=ID=${book_id}      expected_status=200
      log    ${get_response.json()}
      Should be Equal as Strings     ${book_name}    ${get_response.json()}[0][book_name]


Delete the Book from database
        [Tags]      API
        &{delete_req}=      Create Dictionary       ID=${book_id}
       ${delete_resp}=   POST    ${base_url}/Library/DeleteBook.php      json=${delete_req}      expected_status=200
       log      ${delete_resp.json()}
       Should be Equal as Strings   book is successfully deleted    ${delete_resp.json()}[msg]
```

# List

While creating the list we need to give ```@{listVar}``` but while using the list variable then ```${listVar}```

its not in that way but still we could use that interchangably. But when we use ```@``` then the elements of the list can be passed as an arguments for the keywords. For example if a keyword expects 3 arguments then i have to provide 3 values with the tab indentation but what if i have my 3 values in a list and i need to unpack and send to the that keyword as an individual arguments at this time i can use the ```@{listvar}``` which will unpack the list elements and pass to the keyword as an argument.

But the ```${listvar}``` is treated as an one argument as a whole (it won't unpack the list elements)

![image](https://user-images.githubusercontent.com/69865283/217982882-a2c18485-214f-40c4-91b8-14e75b2ce342.png)

# Switch Window

![image](https://user-images.githubusercontent.com/69865283/218241036-932b07d7-849b-420b-9e76-e37c944ab47f.png)

![image](https://user-images.githubusercontent.com/69865283/218241054-ec135a88-1bd4-4ea4-8c3e-270e35a8b8fa.png)







