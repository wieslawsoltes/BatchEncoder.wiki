### Variables

* `$InputDrive$`
* `$InputDir$`
* `$InputName$`
* `$InputExt$`
* `$InputPath$`
* `$InputFolder[index]$`
* `$Name$`
* `$Ext$`

You can also combine plain text with variables. The variables can be used multiple times.

### Defaults

There are many possible output path configurations. Below are default output path configurations.

```
$InputPath$

$InputPath$\\$Name$.$Ext$
$InputPath$\\$Name$_converted.$Ext$
$InputPath$\\$Name$$InputExt$.$Ext$
$InputPath$\\$InputName$.$Ext$
$InputPath$\\$InputName$_converted.$Ext$

$InputPath$\\$Ext$\\$Name$.$Ext$
$InputPath$\\$Ext$\\$Name$_converted.$Ext$
$InputPath$\\$Ext$\\$Name$$InputExt$.$Ext$
$InputPath$\\$Ext$\\$InputName$.$Ext$
$InputPath$\\$Ext$\\$InputName$_converted.$Ext$

$InputPath$\\Converted\\$Name$.$Ext$
$InputPath$\\Converted\\$Name$_converted.$Ext$
$InputPath$\\Converted\\$InputName$.$Ext$
$InputPath$\\Converted\\$InputName$_converted.$Ext$
$InputPath$\\Converted\\$Ext$\\$Name$.$Ext$
$InputPath$\\Converted\\$Ext$\\$Name$_converted.$Ext$
$InputPath$\\Converted\\$Ext$\\$InputName$.$Ext$
$InputPath$\\Converted\\$Ext$\\$InputName$_converted.$Ext$

C:\\Output
C:\\Output\\$Name$.$Ext$
C:\\Output\\$Name$_converted.$Ext$
C:\\Output\\$InputName$.$Ext$
C:\\Output\\$InputName$_converted.$Ext$
C:\\Output\\$InputFolder[0]$\\$Name$.$Ext$
C:\\Output\\$InputFolder[0]$\\$InputName$.$Ext$
C:\\Output\\$InputFolder[1]$\\$InputFolder[0]$\\$Name$.$Ext$
C:\\Output\\$InputFolder[1]$\\$InputFolder[0]$\\$InputName$.$Ext$
C:\\Output\\$InputFolder[2]$\\$InputFolder[1]$\\$InputFolder[0]$\\$Name$.$Ext$
C:\\Output\\$InputFolder[2]$\\$InputFolder[1]$\\$InputFolder[0]$\\$InputName$.$Ext$

Converted
Converted\\$Name$.$Ext$
Converted\\$Name$_converted.$Ext$
Converted\\$InputName$.$Ext$
Converted\\$InputName$_converted.$Ext$
Converted\\$InputFolder[0]$\\$Name$.$Ext$
Converted\\$InputFolder[0]$\\$InputName$.$Ext$
Converted\\$InputFolder[1]$\\$InputFolder[0]$\\$Name$.$Ext$
Converted\\$InputFolder[1]$\\$InputFolder[0]$\\$InputName$.$Ext$
Converted\\$InputFolder[2]$\\$InputFolder[1]$\\$InputFolder[0]$\\$Name$.$Ext$
Converted\\$InputFolder[2]$\\$InputFolder[1]$\\$InputFolder[0]$\\$InputName$.$Ext$

$InputDrive$\\$Name$.$Ext$
$InputDrive$\\$InputName$.$Ext$

$InputDrive$\\$InputDir$\\Converted\\$Name$.$Ext$
$InputDrive$\\$InputDir$\\Converted\\$InputName$.$Ext$

$InputDrive$\\Converted\\$Name$.$Ext$
$InputDrive$\\Converted\\$InputName$.$Ext$

C:\\$InputDir$\\$Name$.$Ext$
C:\\$InputDir$\\$InputName$.$Ext$

C:\\Converted\\$InputDir$\\$Name$.$Ext$
C:\\Converted\\$InputDir$\\$InputName$.$Ext$
```

### Examples

`TODO`
