#### __has_include()

> 用宏`__has_include`来检查是否引入了`<YYKit/YYKit.h>`这个文件，如果是则通过导入Framework的形式导入文件，不是则以头文件形式导入。 

格式:

```objc
#if __has_include(<YYKit/YYKit.h>)
#import <YYKit/YYKitMacro.h>//Framework的形式导入文件
#else
#import "YYKitMacro.h"//头文件形式
#endif
```

#### FOUNDATION_EXPORT

> 定义一个全局的常量以便在 Objective-C 的项目中使用。
可以通过创建一个头文件.

例子:
比如 Constants.h，然后在头文件声明如下：

```objc
FOUNDATION_EXPORT NSString *const MyFirstConstant;
FOUNDATION_EXPORT NSString *const MySecondConstant;
```

然后在你的执行文件中 Constants.m 中：

```objc
NSString *const MyFirstConstant = @"FirstConstant";
NSString *const MySecondConstant = @"SecondConstant";
```

将你的 Constants.m 文件添加到你的 application/framework 的 target 中。这样你就可以使用这些全局的常量了。

使用的 FOUNDATION_EXPORT 缘由：
> 当你在 objective-c 中引入了 Foundation Framework 之后，你最好是用 FOUNDATION_EXPORT 来代替 extern, 因为在 NSObjCRuntime.h 中它包括了一些 C 和 C++ 的库，为了能更好的和这些 C 和 C++ 库兼容，所以建议用 FOUNDATION_EXPORT。

#### YYKitVersionNumber 和 YYKitVersionString

> 源码定义了：
双整型变量YYKitVersionNumber 和 无符号字符常量YYKitVersionString


这么做意图何在？

我们都知道导入一个库使用cocopod或者手动导入，然后#import "xxx.h"不就得了。此时，我们就不得步了解Carthage了，Carthage会将所有的库打包成动态库，即Framework。

iOS8以后苹果允许开发者创建和使用动态库。其实作者是为了能够支持Carthage来导入这个框架。

`YYKitVersionNumber`和`YYKitVersionString` 就起到了定义了Framework的版本号的功能，让使用框架的用户可以在运行时知道所使用的框架的版本号。

> 注：一般与Carthage的版本tag对应，开发者应该维护这两个值来帮助我们确定框架版本


