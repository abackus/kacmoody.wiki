There's an import error:
~~~~---------------------------------------------------------------------------
ImportError                               Traceback (most recent call last)
<ipython-input-125-87c1698a4c8d> in <module>()
----> 1 numerology(Integer(2),Integer(10),Integer(50))

<string> in numerology(dim, count, dep)

<string> in rm(self, depth)

/opt/sagemath-8.7/local/lib/python2.7/site-packages/sage/misc/cachefunc.pyx in sage.misc.cachefunc.CachedMethodCallerNoArgs.__call__ (build/cythonized/sage/misc/cachefunc.c:12705)()
   2310         if self.cache is None:
   2311             f = self.f
-> 2312             self.cache = f(self._instance)
   2313         return self.cache
   2314

/opt/sagemath-8.7/local/lib/python2.7/site-packages/sage/combinat/root_system/cartan_matrix.pyc in symmetrized_matrix(self)
    512             [ 0  0  0 -2  2]
    513         """
--> 514         M = matrix.diagonal(list(self.symmetrizer())) * self
    515         M.set_immutable()
    516         return M

/opt/sagemath-8.7/local/lib/python2.7/site-packages/sage/matrix/special.pyc in diagonal_matrix(arg0, arg1, arg2, sparse)
    810
    811     # sanity check for entries
--> 812     from numpy import ndarray
    813     if not isinstance(entries, (list, tuple, ndarray)):
    814         entries = list(entries)

/opt/sagemath-8.7/local/lib/python2.7/site-packages/numpy/__init__.py in <module>()
    138
    139     # Allow distributors to run custom init code
--> 140     from . import _distributor_init
    141
    142     from . import core

ImportError: cannot import name _distributor_init
~~~~

At first I thought this might be caused by nonsymmetrizable generalized Cartan matrices, since it didn't arise until I added support for them, but I checked every matrix with is_symmetrizable and it still happens, so what gives?