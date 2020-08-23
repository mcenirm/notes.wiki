## referencing source files in .spec

In `%prep`, `%build`, etc scripts, the `Source0`, `Source1`, etc files can be referenced using:

* `%{S:N}`, where "N" is the index. Note: The "S" must be capital.

Example: Verifying checksum on a source file

```rpmspec
...
Source0:  https://example.com/%{name}/release/%{name}-%{version}.tar.gz
Source1:  %{name}-%{version}.tar.gz.sha256
...
%prep
cp "%{S:0}" ./
sha256sum -c "%{S:1}"
%setup -q ...
```
