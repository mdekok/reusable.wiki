[wkhtmltopdf.org](https://wkhtmltopdf.org)

whhtmltopdf uses the Qt WebKit rendering engine to generate pdf files.

Pros:
* Not using GDI+, which is not available using Azure Functions.
* Support for C# by using [WkHtmlToPdf-DotNet](https://github.com/HakanL/WkHtmlToPdf-DotNet).
* Deployment to Linux based docker available, so Azure Container App possible. Which is better than hosting a solution in an Azure Web App.
* For now it is a working solution for LRT.

Cons:
* Deployment is big, Azure Functions deployment returns size errors (sometimes).
* Does not support CSS3, so writing working CSS is a real challenge.
* Did not get links to external CSS working.
* Maintainer directs to other solutions ([Status](https://wkhtmltopdf.org/status.html)). Alternatives could be: [WeasyPrint](https://github.com/Kozea/WeasyPrint/) or [Puppeteer](https://pptr.dev/).