1. 新建DLL工程，修改C++语言标准为ISO C++17标准(/std:c++17)
2. 在C/C++-预处理器-预处理定义中添加"__DLLEXPORT"
3. 在C/C++预编译头-预编译头中使用"不使用预编译头"
4. 在生成事件-生成后事件的命令行中填入生成dll后要复制的位置
    copy $(TargetPath) $(ProjectDir)..\MyConsoleApp\x64\Debug\$(TargetFileName) /y
    copy $(TargetPath) $(ProjectDir)..\MyCSharpClient\bin\Debug\netcoreapp3.1\$(TargetFileName) /y
