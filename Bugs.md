Currently I'm getting a float ZeroDivisionError when considering large-depth root multiplicities. The traceback and how to replicate is as follows:
~~~~sage: load("kacmoody.sage")
sage: numerology(2,50,50)
---------------------------------------------------------------------------
ZeroDivisionError                         Traceback (most recent call last)
<ipython-input-268-45c178af49f3> in <module>()
----> 1 numerology(Integer(2),Integer(50),Integer(50))

<string> in numerology(dim, count, dep)

<string> in rm(self, depth)

/opt/sagemath-8.7/local/lib/python2.7/site-packages/sage/rings/integer.pyx in sage.rings.integer.Integer.__div__ (build/cythonized/sage/rings/integer.c:13460)()
   1953             return y
   1954
-> 1955         return coercion_model.bin_op(left, right, operator.truediv)
   1956
   1957     cpdef _div_(self, right):

/opt/sagemath-8.7/local/lib/python2.7/site-packages/sage/structure/coerce.pyx in sage.structure.coerce.CoercionModel.bin_op (build/cythonized/sage/structure/coerce.c:10074)()
   1164             self._record_exception()
   1165         else:
-> 1166             return PyObject_CallObject(op, xy)
   1167
   1168         if op is mul:

ZeroDivisionError: float division by zero~~~~