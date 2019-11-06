"Expression Variable" conditions allow you to test the value of an expression value. This new feature
of version 3.5 is a shortcut. Prior to 3.5, testing a variable/expression had to be done by using a
self-referencing "Device State" condition, and the variable/expression had to be exported. As of 3.5,
any variable/expression can be testing using the "Expression Variable" condition type, and it is not
necessary to export the variable.

All of the same operators available to "Device State" conditions are available except "updates,"
so it is possible to make both string and mathematical comparisons. It is also possible to use
variable references in the operand(s).