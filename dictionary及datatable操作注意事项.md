* 复制datatable时，不能直接赋值，例如dt1=dt2，会导致dt1的column变化时，dt2也发生变化。需要用dt1=dt2.copy
https://forum.uipath.com/t/how-create-distinct-copy-of-datatable/5997

* dictionary循环时，需要注意选择for each的类型参数（typeargument），为system.collections.generaic.keyvaluepair...