## instalation:
`yum install -y yum-utils`

## download a rpm package:
`yumdownloader --downloadonly <package name>`

## download a rpm and specify a destination dir:
`yumdownloader --downloadonly --destdir=<dir> <package name>`

## download a rpm, specify a destination dir and include dependency packages:
`yumdownloader --downloadonly --destdir=<dir> --resolve <package name>`