We can create composite columns:
a) in query: firstname || ' '  || lastname as full_name
b) in code: 
   Override GetDataTable

`public override DataTable GetDataTable(string sql)`
`{`
    `var dt = base.GetDataTable(sql);`
    `var column_full_name = dt.Columns.Add("full_name", typeof(string));`
    `int i = 0;`
    `foreach (DataRow r in dt.Rows)`
    `{`
        `var fn = r.GetString("firstname");`
        `var ln = r.GetString("lastname");`
        `r[column_full_name] = $"{fn} {ln}";`
    `}`
    `return dt;`
`}`

### Code version:

#### Advantages:
Possibility of sharing code
Possibility of using cache
Simpler complex expressions compared to case when   

#### Disadvantages:
Cannot be used for filtering and sorting



