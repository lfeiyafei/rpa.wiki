直接Assign即可：
例如先定义list，new List(of string)

 l_rev_tpye=
(From row in dt_list_rev.AsEnumerable() Select Convert.Tostring(row("收款类型"))).ToList()