# Column appearance
Default column appearance set with method:
FormItem.SetItemDefaults(def);

            FormItemDefault def = new FormItemDefault();
            def.ColumnName = "MyTableID";
            def.Title = "My id of Table";
            def.AllowEmptyValue = false;

            def.WebInputType = KocStack.Web.WebInputType.ComboBox;
            def.SelectListSource = new SelectListSourceDB()
            {
                db = DefaultDb.defaultDB,
                Name = "MyTableID",
                Sql = "select MyTableID, Name as val from dbo.MyTable order by Name"
            };
            FormItem.SetItemDefaults(def);


Several most used options you find in enum: KocStack.Web.WebInputType.???

For specific cases use:

    public class FormItemDefaultsTest : FormItemDefault
    {
        public override string RenderInputField(FormItem me, string name, WebInputType inputType, object value, string caption, string extInputClass = null, bool? readOnly = null, string displayFormat = null)
        {
            return "<div>MyControlHtml</div>";
        }
    }





