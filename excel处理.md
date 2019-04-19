* 写excel时，不覆盖已有数据，在最后一行添加：
Index = dt.rows.count + 1
Write Cell – “B”+index.tostring

* 写入公式时，若希望显示公式结果，而非被当作文本显示出公式本身，那么需要用excel的write range，而不能用workbook下的write range：<br/>
If you use the Write Range activity associated with the Excel Application Scope it should work. Workbook actions will not do if you try to write formulas, it will just write the formula as a literal value<br/>
https://forum.uipath.com/t/workbook-write-range-to-excel-with-formula/26084
