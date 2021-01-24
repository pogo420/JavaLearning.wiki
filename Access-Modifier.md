**Access Modifier**

|layers|default|private|protected|public|
|---|---|---|---|---|
|Same Class|Y|Y|N|Y|
|Same Package and subclass|Y|N|N|Y|
|Same Package not subclass|Y|N|N|Y|
|Different package and subclass|N|N|Y|Y|
|Different package and not subclass|N|N|N|Y|


_Protected is perfect for frameworks. To use in different subclass we need to extend the subclass._

_Default members are only visible in same package. Can’t be accessed outside the package._
