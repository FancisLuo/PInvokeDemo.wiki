1. 新建项目-CSharp控制台
2. 将生成的dll拷贝到对应的目录下
3. 测试
DLLInterface.cs
```
    public class DLLInterface
    {
        private const string DllName = "CPPDemoDll.dll";

        [DllImport(DllName, EntryPoint = "Add")]
        private extern static int Add(int a, int b);

        public static int DLL_Add(int a, int b)
        {
            return Add(a, b);
        }
    }
```

Program.cs
```
    class Program
    {
        static void Main(string[] args)
        {
            DLLInterface.InitPrint();

            var result = DLLInterface.DLL_Add(2, 4);
            Console.WriteLine($"Add result = {result}");
        }
    }
```