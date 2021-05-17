`@using KocStack.Data;`

`@using KocStack.Web.Grid;`

`@using KocStack.Web.HtmlExtensions;`

`@using KocStack.Web.Bootstrap;`

`@using KocStack.Reflection;`

`@model object`
`@{`
    `//ViewBag.Title = "DataCenter";`
    `Layout = "~/Views/Shared/_LayoutK.cshtml";`
`}`

`@Html.Partial("_menu")`

`<h2>@ViewBag.Title</h2>`

`<a asp-area="sys"></a>`

`<form id='itemForm' method='post' role='form' class='xform-inline' action="@Url.Action("Save")">`

    `@FormItems.Create(Model, false, null, true, new FormItemsOptions() { AllowHidePK = true })`
    `@(new FormActionPanel() { HideDelete = Model.TryGetPropertyValue("IsNew", false) })`

`</form>`