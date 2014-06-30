The len() problem.
When SEJITS parsing an AST, the following code should be parsable

``
a = numpy.ones([1024])
for index in range(len(a)):
     a[index] = a[index]*2
``
