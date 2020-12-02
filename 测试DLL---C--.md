1. 新建项目-c++控制台
2. C/C++-常规-附加包含目录中添加"../CPPDemoDll"
3. 链接器-常规-附加库目录中添加"./x64/Debug"
4. 链接器-输入-附加依赖项中添加"CPPDemoDll.lib"
5. 测试：
`#include <iostream>`

`#include "DllInterface.h"`

`int main()`
`{`
    `std::cout << Add(3, 4) << std::endl;`
    `std::cout << "Hello World!\n";`
`}`