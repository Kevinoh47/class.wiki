## Readings include:

* https://airbnb.io/enzyme/docs/api/render.html
* https://airbnb.io/enzyme/docs/api/shallow.html
* https://airbnb.io/enzyme/docs/api/mount.html
* https://jestjs.io/docs/en/snapshot-testing
* https://medium.com/@jeffreyrussom/react-continuous-deployments-with-aws-codepipeline-f5034129ff0e
* https://medium.freecodecamp.org/how-to-continuously-deploy-a-static-website-in-style-using-github-and-aws-3df7ecb58d9c

### and also:

* https://www.seleniumhq.org/
* http://webdriver.io/
* http://www.nightmarejs.org/

### bookmark:

* https://airbnb.io/enzyme/docs/api/
* http://www.nightmarejs.org/
* http://aws.amazon.com/

## Notes on the Readings

Unfortunately, I find the airbnb documentation to be poorly written, poorly organized, and lacking context. 

Enzyme is the airbnb-supported framework for testing react. It supports static rendering for analyzing the html structure, shallow rendering (useful for unit tests), and full rendering via the mount method, which allows for greater depth of assertions.  

Jest supports snapshot testing, which allows the developer to prevent unwanted changes from one checkin to the next.

Selenium, Webdriver and Nightmare are browser automation tools for integration tests, possibly even acceptance tests as well.  Webdriver is a tool also made by Selenium, for binding commands, works with a variety of tools, and touts its synchronous command handling. Nightmare sports a simple English language interface. 

For now at least, our tests leverage the enzyme framework for rendering react fragments, and jest for making test assertions and snapshot comparisons. We aren't yet using automation tools. 








