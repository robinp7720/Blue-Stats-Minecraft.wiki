## URLs are not working properly
### Apache
The apache .htaccess file should work out of the box in any root and sub directory of a webserver. If you have problems with url rewriting, it is most likely due to a faulty .htaccess file in a directory above you BlueStats directory. Please note that the .htaccess file provided is only an example and may not work in every situation. Thus, no help will be provided with this this file.To configure the urls, go to the BlueStats-Url plugin in the advanced admin section. There, set the urls too the following:
`https://www.example.com/pathToStats/{page}/{player}/` for the player url, `https://www.example.com/pathToStats/{page}/` for the default url and `https://www.example.com/pathToStats/ajax/` for the ajax base url.

If you have not installed BlueStats into the root directory, you must set your URLs to the correct path relative to your installation.
### Nginx
As nginx does not support URL rewrites in the same way Apache does, no example host file is provided. This also means the default URLs will als not work. Due to this, you will need to set the URLs to their raw form with variables within the url. To configure the urls, go to the BlueStats-Url plugin in the advanced admin section. There, set the urls too the following:
`https://www.example.com/pathToStats/?page={page}&id={player}` for the player url, `https://www.example.com/pathToStats/?page={page}` for the default url and `https://www.example.com/pathToStats/ajax/` for the ajax base url.