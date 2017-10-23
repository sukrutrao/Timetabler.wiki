# Grammar for custom constraints

```
fieldtype            : INSTRUCTOR | SEGMENT | ISMINOR | PROGRAM
value                : [a-zA-Z.-@ ]+
allvalues            : [*]
sameval              : SAME
notsameval           : NOTSAME
listvalues           : { value (, value)* }
values               : allvalues | sameval | notsameval | listvalues
classroomdecl        : CLASSROOM values
slotdecl             : SLOT values
coursedecl           : COURSE values
decl                 : classroomdecl | slotdecl
decls                : decl (, decl)+
fielddecl            : fieldtype values
fielddecls           : fielddecl (AND fielddecl)*
constraint_expr      : coursedecl fielddecls (NOT)? IN decls
constraint_braced    : [(] constraint_or [)]
constraint_not       : NOT constraint_braced
constraint_val       : constraint_expr | constraint_not | constraint_braced
constraint_and       : constraint_val (AND constraint_val)*
constraint_or        : constraint_and (OR constraint_or)*
integer              : [-]?[0-9]+
wconstraint          : constraint_or WEIGHT integer
grammar              : (wconstraint)*
```