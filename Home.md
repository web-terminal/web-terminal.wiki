# web-terminal
### Welcome to the web-terminal wiki!
## start
Global key combination to start `ctrl + shift + 0` for windows or `command + shift + 0` for mac.  
Page key combination to start `double ctrl` for windows or `double command` for mac. The same way to close it.
![](https://github.com/web-terminal/web-terminal/blob/master/js-command.gif)
## commands


### help command
First show all available commands through the `help` command.  
Then use `help [command]` to show the usage of `[command]`.  

Example  
 - `help` show all available commands.
 - `help js` show js command doc.
 - `help cron` show cron command doc.

### js command
The js command allows you to execute a piece of js code or a remote js file on the specified page, and the js command also supports jquery, which means you can use native js or jquery to manipulate any dom element on the specified page. This will be very useful, and it will be able to help you complete tasks you could not do before. At the same time, you can also combine cron commands to complete some timing tasks.

Example  
- `js 'var a = "hello web-terminal"; alert(a);'`  
Execute this js code on the current page.

- `js 'var a = "hello web-terminal"; alert(a);' -u http://www.github.com`  
Execute this js code on the github page. 

- `js https://buttons.github.io/buttons.js -f`  
Execute this remote js file on the current page. 

- `js '$("body").text();'`  
Get the body text content of the current page.
