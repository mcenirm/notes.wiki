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

Found at: https://github.com/rpm-software-management/rpm/blob/145b5f87404e4c811b36bebd34e5602d08debc99/doc/manual/macros#L100


## RPM references

* https://github.com/rpm-software-management/rpm
* http://ftp.rpm.org/max-rpm/index.html
* https://docs.fedoraproject.org/en-US/Fedora_Draft_Documentation/0.1/html-single/RPM_Guide/index.html
* http://rpm.org/documentation.html
* https://rpm-packaging-guide.github.io
