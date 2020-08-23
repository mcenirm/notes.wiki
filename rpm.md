## referencing source files in .spec

In `%prep`, `%build`, etc scripts, the `Source0`, `Source1`, etc files can be referenced using:

* `%{S:N}`, where "N" is the index. Note: The "S" must be capital.
