Driver.quit
Driver.close
Quit方法将退出整个浏览器，而close只是关掉一个tab。但是如果只有一个tab。默认大部分的浏览器将完全退出。

setup方法是初始化的一部分，这个方法将在你写的每个测试功能之前被调用，这里是创建了Firefox WebDriver的实例

在WebDriver里使用XPATH也要小心。 如果有多个元素满足查询，将只有第一个满足条件的被返回。如果没有发现任何元素，将会报NoSuchElementException

在任意元素上都是可以调用send_keys的

托和拽

Element = driver.find_element_by_name(“source”)

Target = driver.find_element_by_name(“target”)

From selenium.webdriver import ActionChains

Action_chains = ActionChains(driver)

Action_chains.drag_and_drop(element, target)