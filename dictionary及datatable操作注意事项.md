* datatable类型初始化： New System.Data.DataTable

* 复制datatable时，不能直接赋值，例如dt1=dt2，会导致dt1的column变化时，dt2也发生变化。需要用dt1=dt2.copy
https://forum.uipath.com/t/how-create-distinct-copy-of-datatable/5997

* https://zhuanlan.zhihu.com/p/35656542
新建Dictionary 先创建变量。方法一：用assign activity。 test_Dictionary = new system.collections.generic.dictionary(of Tkey, Tvalue)。方法二：用Build Dictionary来创建

* dictionary循环时，需要注意选择for each的类型参数（typeargument），为system.collections.generaic.keyvaluepair...

* 更改datatable的列名：
myDataTable.Columns(0).ColumnName = “newColumnName”