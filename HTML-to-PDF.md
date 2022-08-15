# [wkhtmltopdf.org](https://wkhtmltopdf.org)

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

# [SelectPdf](https://selectpdf.com/docs/Index.htm)

Cons:
* Windows only solution

Why separate function to generate PDF-file hosted in an App Service Plan: https://selectpdf.com/docs/SelectPdf-Microsoft-Azure.htm.  
Some coding hints: https://selectpdf.com/html-to-pdf-with-net-core-and-azure-functions/
[Deployment](https://selectpdf.com/docs/Deployment.htm): Select.Html.dep need to be deployed (Content and copy to output idf newer).

SelectPdf works with Azure Functions, starting with Azure Functions SDK 3.0.Due to platform restrictions, SelectPdf uses a more restricted rendering engine with Azure Functions. The hosting plan should be Premium or App Service Plan, starting with Basic. SelectPdf will not work with an Azure Consumption Plan nor with a Free or Shared App Service Plan. Using a restricted rendering engine causes some features not to be available. To name a few: no support for web fonts, support only for single page PdfHtmlElement objects, no support to exclude elements from conversion.

    public class HtmlToPdfConverter : IHtmlToPdfConverter
    {
      public MemoryStream Convert(
        string htmlString,
        PdfDocumentProperties docProperties)
      {
        MemoryStream stream = new();
        HtmlToPdf converter = new();

        // Landscape orientation on server resulted in page breaks. Seems to be a server problemn.
        // See: https://dev.azure.com/mdekok/Lets%20Ride%20Together/_workitems/edit/895
        // Found following property that prevents these problem:
        // See: https://selectpdf.com/docs/P_SelectPdf_HtmlToPdfOptions_AllowContentHeightResize.htm
        converter.Options.AllowContentHeightResize = false;

        converter.Options.PdfPageSize = PdfPageSize.A4;
        converter.Options.PdfPageOrientation = docProperties.PortretOrientation ? PdfPageOrientation.Portrait : PdfPageOrientation.Landscape;
        converter.Options.AutoFitWidth = HtmlToPdfPageFitMode.AutoFit;

        if (docProperties.Header is string header)
        {
            converter.Options.DisplayHeader = true;
            converter.Header.Height = 25; // default = 45pt
            converter.Header.Add(
                new PdfTextSection(20, 10, header, new Font("Arial", 12)));
        }

        if (docProperties.Footer is string footer)
        {
            converter.Options.DisplayFooter = true;
            converter.Footer.Height = 25; // default = 35pt
            converter.Footer.Add(
                new PdfTextSection(20, 10, footer, new Font("Arial", 8)));
        }

        PdfDocument document = converter.ConvertHtmlString(htmlString);

        document.DocumentInformation.Title = docProperties.Title ?? string.Empty;
        document.DocumentInformation.Author = docProperties.Author ?? string.Empty;
        document.DocumentInformation.CreationDate = DateTime.UtcNow;

        document.Save(stream);
        document.Close();

        return stream;
    }

Calling from function:

    using StreamReader streamReader = new(request.Body);
    NameValueCollection data = System.Web.HttpUtility.ParseQueryString(streamReader.ReadToEnd());

    HttpResponseData response = request.CreateResponse(HttpStatusCode.OK);
    response.Headers.Add("Content-Type", MediaTypeNames.Application.Pdf);

    IHtmlToPdfConverter htmlToPdfConverter = new HtmlToPdfConverter();

    MemoryStream memoryStream = htmlToPdfConverter.Convert(
      data["html"] ?? "(No html)",
      new() {
        Author = data["author"],
        Title = data["title"],
        Header = data["header"],
        Footer = data["footer"]
      });

    await response.WriteBytesAsync(memoryStream.ToArray());
    memoryStream.Dispose();

    return response;
