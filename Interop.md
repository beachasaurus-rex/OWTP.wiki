C is able to interoperate with many languages. This section is intended to provide a few examples of how to use the library with some popular languages.

### C# Interop

I prefer to use static classes to organize external functions that I want to use. This class will import the function that returns the specific volume, given pressure and temperature.

**ImportedFunctions.cs**
```
using System.Runtime.InteropServices;

namespace MyProject
{
    public static class ImportedFunctions
    {
        [DllImport(@"OWTP.dll", CallingConvention = CallingConvention.Cdecl)]
        public static extern double v_P_T(double P, double T);
    }
}
```

You may then use the function like this

**MyClass.cs**
```
using System.Diagnostics;

namespace MyProject
{
    public static class MyClass
    {
        public static void DoSomething(double P, double T)
        {
            double myDouble = ImportedFunctions(P,T);
            Debug.Print($"The specific volume is {myDouble.ToString()} m^3/kg.");
        }
    }
}
```

### Python Interop

Because there are numerous ways to call functions in python from a C DLL, the following method is my preferred method. Note: I used Python version 3.8.3 for this method. There might be slight syntax differences between python versions for this method, but I recommend reading the python documentation for your specific version if this method does not work for it.

```
from ctypes import CDLL, CFUNCTYPE, c_double

#load the library into memory
owtp = CDLL("./Include/OWTP.dll")

#create a function prototype
vptProto = CFUNCTYPE(c_double, c_double, c_double)

#define the API for the function.
vptApi = (1, "P"), (1, "T")

#create the function for use in python
vPT = vptProto(("v_P_T", owtp), vptApi)
```

In English, this is the higher-level explanation of this method:
1. The DLL must be loaded into memory in order for python to do anything with it.
2. A function prototype must be created so that python knows the inputs and outputs of the function that we want to call in python.
3. Define named arguments for each input in the list; this step is technically optional, but I prefer defining everything.
4. Use the function prototype to create a function that will utilize the function in the DLL.

You may then use the function like this using named arguments - note that the order of that you input the named arguments does not matter after they have been defined:
```
myval = vPT(T=300,P=3)
print("%5.10f"%myval)
```

Or if you do not want to use named arguments, then this works just as well:
```
myval = vPT(3,300)
print("%5.10f"%myval)
```

You will get the same value using the function in either way.