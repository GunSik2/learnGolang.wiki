
- * struct * type created using * new *
'''
t = &T{}
var t *T = new(T)
t := new(T)
'''
- * slice * type created using * make *
'''
a := []int{1, 2}
a := make([]int, 2)
'''
- map type created using make
m := make(map(string)Vertex)