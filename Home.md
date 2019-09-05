Welcome to the InstaPy refactoring/Appium dev wiki!


The new structure is for the moment like this:

```
 +-- instapy
    + instapy.py (main class)
    +-- drivers
        + appium_webdriver.py
        + selemium_webdriver.py
        +-- appium_endpoints
            + appium_user.py
            + appium_post.py
            + appium_comment.py
            + xpath_compile.py
        +-- selemium_endpoints
            + selenium_user.py
            + selenium_post.py
            + selenium_comment.py
            + xpath_compile.py
    +-- common
        + logger.py
        + quota_management.py
        +-- model
            + user.py
            + post.py
            + comment.py
            + common.py
    +-- engine
        + legacy_engine.py
        + fsm_engine.py
```
the class inherits like this:
Common->User->AppiumUser

in the engine, we should only be working with a WebDriver (abstract class of AppiumWebDriver and SeleniumWebDriver), User, Post, Comment classes