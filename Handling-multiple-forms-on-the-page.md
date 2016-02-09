## Handling multiple forms on the page

### What?
If you attempt to submit form in Sitecore all controller actions with `HttpPost` ActionMethodSelector will be executed. This causes all form submission actions to be handled while you actually only want to handle the one that is submitted by the visitor. In order to help the controllers understand what form actually fired, we have been using the following approach successfully.

### How?
Solution:

In your form you will need to call a method which will add the hidden input containing the rendering uniqueId like so:
`@Html.FormHandler()` from **Foundation.SitecoreExtensions** library.
As result of this method new hidden input element will be added into form:
```xml
<input name="uid" type="hidden" value="09f203da-ee7f-44dd-9959-2de246e077a6" />
```
_Make sure that your **Get** action has no `HttpGet` ActionMethodSelector and you has only one form per rendering._

And apply `ValidateRenderingId` attribute to POST action
So you controller will look like
```c#
public class SampleController : Controller
{
   ...
  //sample HttpGet action
  public ActionResult DoSomething()
  {
    return this.View();
  }

  //sample HttpPost action
  [HttpPost]
  [ValidateRenderingId]
  public ActionResult DoSomething(SomeModel model)
  {
    ...
    return this.View(model);
  }
} 
```

And view will look like 
```c#
@using (Html.BeginRouteForm(MvcSettings.SitecoreRouteName, FormMethod.Post))
{
  @Html.FormHandler()
  ...
}
```

[Source](http://reinoudvandalen.nl/blog/ultimate-fix-for-multiple-forms-on-one-page-with-sitecore-mvc/)