# Test Case
In test case part, we use unittest and selenium to write the test case. First, we will build a firefox browser by the code below. 
```
    def setUp(self):
        self.browser = webdriver.Firefox()
        self.addCleanup(self.browser.quit)
```
After that, we can access to our page by get method in http. Just like this
```
    def testPage(self):
        self.browser.get("http://ec2-18-188-178-199.us-east-2.compute.amazonaws.com:8080/home/")
```

If we want to test signup, we need to set up some names in our website, then we can access those button by names.
![Figure 1](https://github.com/Azurisky/Foundation-of-software-engineering/blob/master/Final/signup.png)
And you can access them like this
```
        elem = self.browser.find_element_by_name("username")
        elem.send_keys('test0422_2')
        elem = self.browser.find_element_by_name("password1")
        elem.send_keys('qazwsxedc')
        elem = self.browser.find_element_by_name("password2")
        elem.send_keys('qazwsxedc')
        elem = self.browser.find_element_by_name("signup")
        elem.click()
```
If you see the message like below, it means you pass the test!
![Figure 2](https://github.com/Azurisky/Foundation-of-software-engineering/blob/master/Final/testOK.png)