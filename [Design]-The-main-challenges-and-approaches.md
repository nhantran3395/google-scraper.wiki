## The main challenges
### 1. Hide Scrapper IP
* Need a way to hide the Scrapper API IP to avoid Google blocking the search request when uploading a file with a high number of keywords
### 2. Stream results as they are available
* The UI needs to show search results right when they are available
### 3. Parse HTML document from Google search
* The API needs to have the functionality to parse the HTML document from the Google search response
### 4. Handle file upload, parse, and validate CSV format
* The API needs to handle, parse, and validate the CSV format uploaded by the UI

## Technical approaches
### 1. Hide Scrapper IP<br/>
* Use a proxy pool for scrapping
### 2. Stream results as they are available<br/>
* Use HTTP Stream
* Write the search result of a keyword as an object to a Node.js Writeable stream
### 3. Parse HTML document from Google search<br/>
* Use an HTML parser library
### 4. Handle file upload, parse, and validate CSV format<br/>
* Use a CSV parser library
* Use Multer to handle file upload
* Use Form Data API on the UI

## References
### 1. Hide Scrapper IP<br/>
* https://docs.scraperapi.com/v/nodejs/
### 2. Stream results as they are available<br/>
* https://www.loginradius.com/blog/engineering/guest-post/http-streaming-with-nodejs-and-fetch-api/
### 3. Parse HTML document from Google search<br/>
* https://cheerio.js.org/docs/intro
### 4. Handle file upload, parse, and validate CSV format<br/>
* https://www.npmjs.com/package/csv-parse
* https://blog.logrocket.com/complete-guide-csv-files-node-js/
* https://blog.logrocket.com/multer-nodejs-express-upload-file/