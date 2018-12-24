### Configuration Propreties -> General
```less
Target Platform Version: "8.1"
Platform Toolset: "Visual Studio 2015 - Windows XP (v140_xp)"
```

### Configuration Propreties -> C/C++ -> Code Generation 
```
Runtime Library: Multi-threaded (/MT)
```

### Configuration Propreties -> C/C++ -> Precompiled Headers
```
Precompiled Headers: Not Using Precompiled Headers
```

### Configuration Properties -> C/C++ -> Preprocessor -> Preprocessor Definitions
```
_CRT_SECURE_NO_WARNINGS
```

# Some projects (cUrl):

### Configuration Properties -> Linker -> System -> SubSystem
```
Console (/SUBSYSTEM:CONSOLE)
```

### Configuration Properties -> Linker -> Input -> Additional Dependencies
```
Normaliz.lib
Ws2_32.lib
Wldap32.lib
Crypt32.lib
advapi32.lib
```

### Configuration Propreties -> General -> Use of MFC
```
Use MFC in a Static Library
```

### Configuration Propreties -> General -> Character set
```
Use Unicode Character Set
```