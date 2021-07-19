    public  class TimeOnlyColumn : GridColumn
    {
        public TimeOnlyColumn()
        {
        }
        public override string MvcCellString(DataRow r)
        {
            var s = string.Format(System.Globalization.CultureInfo.InvariantCulture, "{0:0.00}", r[this.GetDataFieldName()]);
            return s.Replace(".", ":");
        }
    }

Use it in GetGridDefinition
