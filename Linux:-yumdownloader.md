## Instalation:
`yum install -y yum-utils`

## Download a rpm package:
`yumdownloader --downloadonly <package name>`

## Download a rpm and specify a destination dir:
`yumdownloader --downloadonly --destdir=<dir> <package name>`

## Download a rpm including dependency packages:
`yumdownloader --downloadonly --destdir=<dir> --resolve <package name>`