## before/after
```less
connect
\x63\x6f\x6e\x6e\x65\x63\x74 
```
## c++ source code
```c++
#include <iostream>
#include <sstream>

using namespace std;

int main()
{
  string str = "connect";
  string stream ss;

  for(int i=0;i<str.length();i++)
  {
    ss<<hex<<"\\x"<<int(str[i]);
  }

  cout<<ss.str();
  return 0;
}