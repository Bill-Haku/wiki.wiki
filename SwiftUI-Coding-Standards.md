# Swift / SwiftUI 开发代码规范

> 本规范尚未编写完成，欢迎各位提出意见和建议。

## Swift 代码格式

### 1.使用空格而不是制表符Tab缩进

不要在工程里使用Tab键，使用空格来进行缩进。在`Xcode > Preferences > Text Editing`将Tab和自动缩进都设置为**4**个空格。

### 2.每行最多80个字符

在`Xcode > Preferences > Text Editing > Page guide at column:`中将最大行长设置为**80**，过长的一行代码将会导致可读性问题。

### 3.确保每个文件结尾都有空白行

### 4.确保每行都不以空白字符作为结尾


>（Xcode -> Preferences -> Text Editing -> Automatically trim trailing whitespace + Including whitespace-only lines)

### 5.函数书写

一个典型的Swift函数应该是这样的：

```swift
func createDataSource(recid: Int) -> Void {

}
```

如果一个函数有特别多的参数或者名称很长，应该将其按照参数左对齐分行显示：

```swift
func createDataSource(recid: Int,
                      name: String,
                      age: Int,
                      dataSource: Array<Any>) -> Void {
    
}
```

**函数与函数之间应空一行。**

### 6.字典、数组书写

```swift
let dict: Dictionary<String, Any> = [
    "age":17,
    "name":"Jack",
    "location":"China"
]

let myArray = [1, 2, 3, 4, 5]

let arr: Array<String> = [
    "hello",
    "world",
    "apple",
    "iphone"
]
```

### 7.当调用的函数有多个参数时，每一个参数另起一行，并比函数名多一个缩进。

```swift
someFunctionWithManyArguments(
    firstArgument: "Hello, I am a string",
    secondArgument: resultFromSomeFunction()
    thirdArgument: someOtherLocalVariable)
```

### 8.当遇到需要处理的数组或字典内容较多需要多行显示时，需把 [ 和 ] 类似于方法体里的括号， 方法体里的闭包也要做类似处理。

```swift
someFunctionWithABunchOfArguments(
    someStringArgument: "hello I am a string",
    someArrayArgument: [
        "dadada daaaa daaaa dadada daaaa daaaa dadada daaaa daaaa",
        "string one is crazy - what is it thinking?"
    ],
    someDictionaryArgument: [
        "dictionary key 1": "some value 1, but also some more text here",
        "dictionary key 2": "some value 2"
    ],
    someClosure: { parameter1 in
        print(parameter1)
    })
```

### 9.应尽量避免出现多行断言，可使用本地变量或其他策略

```swift
// 推荐
let firstCondition = x == firstFunction()
let secondCondition = y == secondFunction()
let thirdCondition = z == thirdFunction()
if firstCondition && secondCondition && thirdCondition {
    // TODO
}

// 不推荐
if x == firstFunction()
    && y == secondFunction()
    && z == thirdFunction() {
    // TODO
}
```

### 10.应合理使用注释

- 普通单行注释 //

一般情况下对于重要的逻辑步骤或易混淆或难以理解的代码前使用本注释说明。除此以外，在swift文件顶部一般会注明本文件的内容或用途。一般情况下在被说明代码的上面一行使用，不建议在代码后面使用。

```swift
// 推荐
var str = ""
// 修改str变量的值
str = "a new value"

// 不推荐
var str = ""
str = "a new value" //修改str变量的值
```

> 在Xcode中，选择某一行或某些行的部分或全部内容然后按下⌘ + / 即可自动在该行行首加上//. 一般情况下我们都使用此方法注释掉不需要但暂时不必删除的代码。

- 多行注释 /* */

在注释内容较长需要多行才能显示完时使用。

- 结构性或功能性功能提示: MARK, TODO, FIXME

MARK: 代码文件结构标记，可以显示文件的大致结构和模块，说明建议使用首字母大写。使用MARK可以让Xcode在缩略图上清晰的标注出注释的具体内容，便于在较长的文件中快速找到需要的代码。在SwiftUI文件中，若文件中包含多个View，往往在每个View前使用MARK标记名称。

``` swift
// MARK: - HomeView
struct HomeView: View {
		var body: some View {
      //...
    }
}

// MARK: - DetailView
struct DetailView: View {
  	var body: some View {
      //...
    }
}
```

TODO: 待完成标记，代表此处有需要完成的功能或后续开发。

```swift
// TODO: - 待完成的功能
```

FIXME: 检查标记，通常用于需要检查的地方。方便后期提醒自己。上线前可以全局搜索检查是否有遗漏的内容。

> 在Xcode中，按下control + 6可以打开代码文件结构，找到其中的代码结构和结构性及功能性注释。

- 文档注释： ///

> 在Xcode中，可以通过⌘+⌥+/ 来开快速创建文档注释。

文档注释用于输出代码文档和在写代码时快速查看文档信息。文档注释可以使用多行，但根据Apple Swift开源代码，基本都使用单行注释。

文档注释可以使用于自定义的类型、变量、方法等，但一般常用于方法说明。

``` swift
/// 用户信息
struct UserInfo {
  	/// 昵称
  	var nickName: String
  	/// 性别 ture: 男性, false: 女性
  	var isMale: Bool
}

/// 计算a+b
/// - Parameters
/// 	- a: 加数
/// 	- b: 被加数
/// - Returns: 返回a+b的值
func add(a: Int, b: Int) -> Int {
  	return a + b
}
```

文档注释支持使用MarkDown。另外其他关键字一并说明如下：

```swift
    /**
        两个整数相加
        # 加法（标题一）
        这个方法执行整数的加法运算。
        ## 加法运算（标题二）
        想加个试试看
     
        中间隔着一个横线
        ***
     
		代码块的*使用*方法:
		``(不用添加括号)`

            let num = func add(a: 1, b: 2)
            // print 3
        ``(不用添加括号)`
            
        - c: 参数一
        - d: 参数二
        - f: 参数三
     
        - Parameters:
            - a: 加号左边的整数
            - b: 加号右边的整数
        - Throws: 抛出错误，此方法不抛出错误，只为另外演示注释用法。
        - Returns: 和
     
        - Important: 注意这个方法的参数。
        - Version: 1.0.0
        - Authors: Bill Haku
        - Copyright: 版权所有
        - Date: 2022-01-01
        - Since: 1949-10-01
        - Attention: 加法的运算
        - Note: 提示一下，用的时候请注意类型。
        - Remark: 从新标记一下这个方法。
        - Warning: 警告，这是一个没有内容的警告。
        - Bug: 标记下bug问题。
        - TODO: 要点改进的代码
        - Experiment: 试验点新玩法。
        - Precondition: 使用方法的前置条件
        - Postcondition：使用方法的后置条件
        - Requires: 要求一些东西，才能用这个方法。
        - Invariant: 不变的
     */
    func add(a: Int, b: Int) throws -> Int {
        return a + b
    }
```

> 在Xcode中可以在右边栏的Quick Help中或按住⌥点击变量名或方法名快速查看相关文档说明。另外也有相关工具可以快速导出文档注释。

### 11. 合理使用空白行用于间隔代码块，但不宜太多

在较长的代码中使用空白行分隔代码块，使层次清晰。但不宜太多，否则会使代码看起不够简洁过于冗杂。

一般情况下，不同的部分之间，不同的功能之间，重要的逻辑段之间使用空白行分隔。大括号下不使用空白行分隔。

```swift
struct HomeView: View {
  	var isMe: Bool
  	var title: String
  	@Binding var content: String
  
  	var body: some View {
      	VStack {
          	// 标题栏
          	HStack {
              	//...
            }
          
          	// 主题部分
          	ScrollView {
              	//...
            }
          	.padding()
          
          	//附加内容
          	if isMe {
              	//...
            }
        }
    }
}
```



## 命名规范

- 在Swift中不用如`Objective-C`式 一样添加前缀 (如使用`GuybrushThreepwoode`而不是`LIGuybrushThreepwood`)。

- 用大驼峰命名法（首字母大写）为类型命名 (如 `struct`,` enum`,` class`,` typedef`,` associatedtype` 等)。

- 使用小驼峰命名法 (首字母小写) 为函数，方法，变量，常量，参数等命名。

- 不建议缩写，简写命名，或用单个字母命名。

  ```swift
  // 推荐
  class RoundAnimatingButton: UIButton {
      let animationDuration: NSTimeInterval
      func startAnimating() {
          let firstSubview = subviews.first
      }
  }
  
  // 不推荐
  class RoundAnimating: UIButton {
      let aniDur: NSTimeInterval
      func srtAnmating() {
          let v = subviews.first
      }
  }
  ```

- 如果原有命名不能明显表明类型，则属性命名内要包括类型信息。

  ```swift
  // 推荐
  class ConnectionTableViewCell: UITableViewCell {
      let personImageView: UIImageView
      let animationDuration: NSTimeInterval
      // 作为属性名的firstName，很明显是字符串类型，所以不用在命名里不用包含String
      let firstName: String
      // 虽然不推荐, 这里用 Controller 代替 ViewController 也可以。
      let popupController: UIViewController
      let popupViewController: UIViewController
      // 如果需要使用UIViewController的子类，如TableViewController, CollectionViewController, SplitViewController, 等，需要在命名里标名类型。
      let popupTableViewController: UITableViewController
      // 当使用outlets时, 确保命名中标注类型。
      @IBOutlet weak var submitButton: UIButton!
      @IBOutlet weak var emailTextField: UITextField!
      @IBOutlet weak var nameLabel: UILabel!
  }
  
  // 不推荐
  class ConnectionTableViewCell: UITableViewCell {
      // 这个不是 UIImage, 不应该以Image 为结尾命名。
      // 建议使用 personImageView
      let personImage: UIImageView
      // 这个不是String，应该命名为 textLabel
      let text: UILabel
      // animation 不能清晰表达出时间间隔
      // 建议使用 animationDuration 或 animationTimeInterval
      let animation: NSTimeInterval
      // transition 不能清晰表达出是String
      // 建议使用 transitionText 或 transitionString
      let transition: String
      // 这个是ViewController，不是View
      let popupView: UIViewController
      // 由于不建议使用缩写，这里建议使用 ViewController替换 VC
      let popupVC: UIViewController
      // 技术上讲这个变量是 UIViewController, 但应该表达出这个变量是TableViewController
      let popupViewController: UITableViewController
      // 为了保持一致性，建议把类型放到变量的结尾，而不是开始，如submitButton
      @IBOutlet weak var btnSubmit: UIButton!
      @IBOutlet weak var buttonSubmit: UIButton!
      // 在使用outlets 时，变量名内应包含类型名。
      // 这里建议使用 firstNameLabel
      @IBOutlet weak var firstName: UILabel!
  }
  ```

- 当给函数参数命名时，要确保函数能理解每个参数的目的。

- 根据Apple接口设计指导文档, 如果协议描述的是协议做的事应该命名为名词(如Collection) ，如果描述的是行为，需添加后缀 able 或 ing (如Equatable 和 ProgressReporting)。 如果上述两者都不能满足需求，可以添加Protocol作为后缀，例子见下面。

  ```swift
  // 这个协议描述的是协议能做的事，应该命名为名词。
  protocol TableViewSectionProvider {
      func rowHeight(atRow row: Int) -> CGFloat
      var numberOfRows: Int { get }
      /* ... */
  }
  // 这个协议表达的是行为, 以able最为后缀
  protocol Loggable {
      func logCurrentState()
      /* ... */
  }
  // 因为已经定义类InputTextView，如果依然需要定义相关协议，可以添加Protocol作为后缀。
  protocol InputTextViewProtocol {
      func sendTrackingEvent()
      func inputText() -> String
      /* ... */
  }
  ```

## Swift 代码风格

### 综合

- 尽可能的多使用let，少使用var。

- 当需要遍历一个集合并变形成另一个集合时，推荐使用函数 `map`, `filter` 和 `reduce`

  ```swift
  // 推荐
  let stringOfInts = [1, 2, 3].flatMap { String($0) }
  // ["1", "2", "3"]
  // 不推荐
  var stringOfInts: [String] = []
  for integer in [1, 2, 3] {
      stringOfInts.append(String(integer))
  }
  // 推荐
  let evenNumbers = [4, 8, 15, 16, 23, 42].filter { $0 % 2 == 0 }
  // [4, 8, 16, 42]
  // 不推荐
  var evenNumbers: [Int] = []
  for integer in [4, 8, 15, 16, 23, 42] {
      if integer % 2 == 0 {
          evenNumbers(integer)
      }
  }
  ```

- 建议声明变量时指明类型。

- 如果一个函数有多个返回值，推荐使用 元组 而不是 `inout` 参数， 如果你见到一个元组多次，建议使用`typealias` ，而如果返回的元组有三个或多于三个以上的元素，建议使用结构体或类。

  ```swift
  func pirateName() -> (firstName: String, lastName: String) {
      return ("Guybrush", "Threepwood")
  }
  let name = pirateName()
  let firstName = name.firstName
  let lastName = name.lastName
  ```

- 当使用委托和协议时，请注意避免出现循环引用，基本上是在定义属性的时候使用 `weak` 修饰。

- 在闭包里使用 `self `的时候要注意出现循环引用，使用捕获列表可以避免这一点。

  ```swift
  myFunctionWithClosure() { [weak self] (error) -> Void in
      // 方案 1
      self?.doSomething()
      // 或方案 2
      guard let strongSelf = self else {
          return
      }
      strongSelf.doSomething()
  }
  ```

- `Switch `模块中不用显式使用`break`。

- 断言流程控制的时候不要使用小括号。

  ```swift
  // 推荐
  if x == y {
      /* ... */
  }
  // 不推荐
  if (x == y) {
      /* ... */
  }
  ```

- 在写枚举类型的时候，尽量简写。

  ```swift
  // 推荐
  imageView.setImageWithURL(url, type: .person)
  // 不推荐
  imageView.setImageWithURL(url, type: AsyncImageView.Type.person)
  ```

- 在使用类方法的时候不用简写，因为类方法不如 枚举 类型一样，可以根据轻易地推导出上下文。

  ```swift
  // 推荐
  imageView.backgroundColor = UIColor.whiteColor()
  // 不推荐
  imageView.backgroundColor = .whiteColor()
  ```

- 不建议使用用`self.`修饰，除非必要。

- 在新写一个方法的时候，需要衡量这个方法是否将来会被重写，如果不是，请用 `final `关键词修饰，这样阻止方法被重写。一般来说，`final `方法可以优化编译速度，在合适的时候可以大胆使用它。但需要注意的是，在一个公开发布的代码库中使用 `final `和本地项目中使用 `final `的影响差别很大的。

- 合理使用`private`关键词。这样可以避免不同文件相同名称但不同实现时发生错误。但是若发现属于通用的内容时请取消`private`关键词。

### Switch语句和枚举

- 在使用 `Switch` 语句时，如果选项是有限集合时，不要使用`default`，相反地，把一些不用的选项放到底部，并用 `break` 关键词阻止其执行。

- 与常见的C语言，Java语言等语言不同，Swift 中的 `switch` 选项默认是包含`break`的， 如果不需要，不用显式的使用 `break`关键词。

- 当定义的选项有关联值时，确保关联值有恰当的名称，而不只是类型。

  ```swift
  // (如 使用 case Hunger(hungerLevel: Int) 而不是 case Hunger(Int))
  
  enum Problem {
      case attitude
      case hair
      case hunger(hungerLevel: Int)
  }
  func handleProblem(problem: Problem) {
      switch problem {
      case .attitude:
          print("At least I don't have a hair problem.")
      case .hair:
          print("Your barber didn't know when to stop.")
      case .hunger(let hungerLevel):
          print("The hunger level is \(hungerLevel).")
      }
  }
  ```

- 如果`default` 的选项不应该触发，可以抛出错误 或 断言类似的做法。

  ```swift
  func handleDigit(digit: Int) throws {
      switch digit {
      case 0, 1, 2, 3, 4, 5, 6, 7, 8, 9:
          print("Yes, \(digit) is a digit!")
      default:
          throw Error(message: "The given number was not a digit.")
      }
  }
  ```

### 协议

在实现协议的时候，有两种方式来组织你的代码:

- 使用 // MARK: 注释来分割协议实现和其他代码。
- 使用 extension 在 类/结构体已有代码外，但在同一个文件内。

> 请注意 extension 内的代码不能被子类重写，这也意味着测试很难进行。如果这是经常发生的情况，为了代码一致性最好统一使用第一种办法。否则使用第二种办法，其可以代码分割更清晰。

> 使用而第二种方法的时候，使用 // MARK: 依然可以让代码在 Xcode 可读性更强。

### 数组

1. 基本上不要通过下标直接访问数组内容，如果可能使用如 `.first` 或 `.last`, 因为这些方法是非强制类型并不会崩溃。 推荐尽可能使用 `for item in items` 而不是 `for i in 0..`
2. 不要使用 `+=` 或 `+` 操作符给数组添加新元素，使用性能较好的`.append()`或`.appendContentsOf()`，如果需要声明数组基于其他的数组并保持不可变类型，使用 `let myNewArray = [arr1, arr2].flatten()`，而不是`let myNewArray = arr1 + arr2 `。

### 错误处理

- 假设一个函数 `myFunction` 返回类型声明为 `String`，但是总有可能函数会遇到error，有一种解决方案是返回类型声明为 `String?`， 当遇到错误的时候返回 `nil`。

```swift
func readFile(withFilename filename: String) -> String? {
    guard let file = openFile(filename) else {
        return nil
    }
    let fileContents = file.read()
    file.close()
    return fileContents
}

func printSomeFile() {
    let filename = "somefile.txt"
    guard let fileContents = readFile(filename) else {
        print("不能打开 \(filename).")
        return
    }
    print(fileContents)
}
```

- 实际上如果预知失败的原因，我们应该使用`Swift` 中的 `try/catch` 。

```swift
// 定义 错误对象 结构体如下:
struct Error: ErrorType {
    public let file: StaticString
    public let function: StaticString
    public let line: UInt
    public let message: String
    public init(message: String, file: StaticString = #file, function: StaticString = #function, line: UInt = #line) {
        self.file = file
        self.function = function
        self.line = line
        self.message = message
    }
}

func readFile(withFilename filename: String) throws -> String {
    guard let file = openFile(filename) else {
        throw Error(message: “打不开的文件名称 \(filename).")
    }
    let fileContents = file.read()
    file.close()
    return fileContents
}
func printSomeFile() {
    do {
        let fileContents = try readFile(filename)
        print(fileContents)
    } catch {
        print(error)
    }
}
```

其实项目中还是有一些场景更适合声明为可选类型，而不是错误捕捉和处理，比如在获取远端数据过程中遇到错误，nil作为返回结果是合理的，也就是声明返回可选类型比错误处理更合理。

整体上说，如果一个方法有可能失败，并且使用可选类型作为返回类型会导致错误原因湮没，不妨考虑抛出错误而不是吃掉它。

### 使用`guard`语句

- 总体上，我们推荐使用提前返回的策略，而不是 if 语句的嵌套。使用 guard 语句可以改善代码的可读性。

  ```swift
  // 推荐
  func eatDoughnut(atIndex index: Int) {
      guard index >= 0 && index < doughnuts else {
          // 如果 index 超出允许范围，提前返回。
          return
      }
      let doughnut = doughnuts[index]
      eat(doughnut)
  }
  // 不推荐
  func eatDoughnuts(atIndex index: Int) {
      if index >= 0 && index < donuts.count {
          let doughnut = doughnuts[index]
          eat(doughnut)
      }
  }
  ```

- 在解析可选类型时，推荐使用`guard`语句，而不是`if`语句，因为`guard`语句可以减少不必要的嵌套缩进。

  ```swift
  // 推荐
  guard let monkeyIsland = monkeyIsland else {
      return
  }
  bookVacation(onIsland: monkeyIsland)
  bragAboutVacation(onIsland: monkeyIsland)
  
  // 不推荐
  if let monkeyIsland = monkeyIsland {
      bookVacation(onIsland: monkeyIsland)
      bragAboutVacation(onIsland: monkeyIsland)
  }
  
  // 禁止
  if monkeyIsland == nil {
      return
  }
  bookVacation(onIsland: monkeyIsland!)
  bragAboutVacation(onIsland: monkeyIsland!)
  ```

- 当解析可选类型需要决定在`if`语句和`guard`语句之间做选择时，最重要的判断标准是是否让代码可读性更强，实际项目中会面临更多的情景，如依赖 2 个不同的布尔值，复杂的逻辑语句会涉及多次比较等，大体上说，根据你的判断力让代码保持一致性和更强可读性， 如果你不确定`if`语句和`guard`语句哪一个可读性更强，建议使用`guard`。

  ```swift
  // if 语句更有可读性
  if operationFailed {
      return
  }
  // guard 语句这里有更好的可读性
  guard isSuccessful else {
      return
  }
  // 双重否定不易被理解 - 不要这么做
  guard !operationFailed else {
      return
  }
  ```

- 如果需要在2个状态间做出选择，建议使用`if`语句，而不是使用`guard`语句。

  ```swift
  // 推荐
  if isFriendly {
      print("你好, 远路来的朋友！")
  } else {
      print(“穷小子，哪儿来的？")
  }
  // 不推荐
  guard isFriendly else {
      print("穷小子，哪儿来的？")
      return
  }
  print("你好, 远路来的朋友！")
  ```

- 你只应该在在失败情形下退出当前上下文的场景下使用`guard`语句，下面的例子可以解释`if`语句有时候比`guard`语句更合适 – 我们有两个不相关的条件，不应该相互阻塞。

  ```swift
  if let monkeyIsland = monkeyIsland {
      bookVacation(onIsland: monkeyIsland)
  }
  if let woodchuck = woodchuck where canChuckWood(woodchuck) {
      woodchuck.chuckWood()
  }
  ```

- 我们会经常遇到使用`guard`语句拆包多个可选值，如果所有拆包失败的错误处理都一致可以把拆包组合到一起 (如 `return`,` break`, `continue`,`throw` 等).

  ```swift
  // 组合在一起因为可能立即返回
  guard let thingOne = thingOne,
      let thingTwo = thingTwo,
      let thingThree = thingThree else {
      return
  }
  // 使用独立的语句 因为每个场景返回不同的错误
  guard let thingOne = thingOne else {
      throw Error(message: "Unwrapping thingOne failed.")
  }
  guard let thingTwo = thingTwo else {
      throw Error(message: "Unwrapping thingTwo failed.")
  }
  guard let thingThree = thingThree else {
      throw Error(message: "Unwrapping thingThree failed.")
  }
  ```

## SwiftUI 代码规范

### 控件使用

#### Text

Text是SwiftUI中的常见UI控件，一般情况下用于显示文字。但需要注意，一些拥有对应控件的特殊的常见与文字的组合形式，如图像和文字的组合，应当使用对应的控件，如Label。

#### VStack HStack ZStack

这三个Stack是使用SwiftUI对控件位置进行排版控制的主要模块。尽管其严格意义上来讲不属于控件，而属于控件的容器。但是在这里仍然将其按照控件作简要的介绍和说明。

##### VStack

VStack中的控件将纵向排列。由于手机场景下竖屏操作是主要的场景，该Stack也是最常用的Stack。一般情况下，各种用到的其他的控件都需要放在VStack中以确保主体是按照竖着的顺序排列的。尽管简单情况下，SwiftUI默认也会将控件纵向排列。

``` swift
// 推荐
var body: some View {
  VStack {
    Text("Text1")
    Text("Text2")
  }
}

// 不推荐
var body: some View {
  Text("Text1")
  Text("Text2")
}
```

默认情况下，SwiftUI会讲VStack中的控件居中排列。当需要靠左或靠右对齐时，请使用`alignment`参数来指定对齐方式，而不要使用在控件中嵌套`HStack`和`Spacer()`的方式。

```swift
// 推荐
var body: some View {
  VStack(alignment: .leading) {	//Vstack中的内容靠左对齐
    Text("Text")
    Image("image")
    SubView()
  }
}

// 不推荐
var body: some View {
  VStack {
    HStack {
      Text("Text")
      Spacer()
    }
    HStack {
      Image("image")
      Spacer()
    }
    HStack {
      SubView()
      Spacer()
    }
  }
}
```

##### HStack

HStack中的控件将横向排列。具体使用方法上与VStack类似。同理，HStack中的内容默认居中排列，若要靠上或靠下排列，应当使用`alighment`参数。不过这样的情况并不常见。

##### ZStack

ZStack中的控件将按照从上到下依次重叠的方式排列。默认情况下，ZStack中先出现的控件放在最底层。以下是一段示例代码：

``` swift
let colors: [Color] =
    [.red, .orange, .yellow, .green, .blue, .purple]

var body: some View {
    ZStack {
        ForEach(0..<colors.count) {
            Rectangle()
                .fill(colors[$0])
                .frame(width: 100, height: 100)
                .offset(x: CGFloat($0) * 10.0,
                        y: CGFloat($0) * 10.0)
        }
    }
}
```

代码效果如图所示：

![ZStackDemo](https://docs-assets.developer.apple.com/published/5ce47ef59a84b346d733bcf2f4a7853e/SwiftUI-ZStack-offset-rectangles@2x.png)

同样的，ZStack提供了`alignment`参数用于控制对齐方式，否则默认居中对齐。

```swift
var body: some View {
    ZStack(alignment: .bottomLeading) {	//靠左下角对齐
        Rectangle()
            .fill(Color.red)
            .frame(width: 100, height: 50)
        Rectangle()
            .fill(Color.blue)
            .frame(width:50, height: 100)
    }
    .border(Color.green, width: 1)
}
```

![ZStackAlignment](https://docs-assets.developer.apple.com/published/b18f4156c9780e8200b05194bff17db4/SwiftUI-ZStack-alignment@2x.png)

#### Button

Button 即按钮，一般由两部分组成。通俗的来讲，其一是按下Button后执行的内容，其二是Button的UI表达形式。绝大多数常见的控件都可被作为Button响应按下后的动作。Button的UI形式，常见的有两种，其一是单独的可点击的文字，没有其他任何特殊修饰。其二则是由一个或多个控件及其修饰符组成的整体。对于第一种情况，我们推荐直接传入文字内容作为参数，而不使用Text控件来描述文字内容。

``` swift
// 推荐
Button("Sign In", action: signIn)

// 一般形式
Button(action: signIn) {
  Text("Sign In")
}
```

对于第二种情况，则参考上述的一般形式，将UI部分置于大括号内。

```swift
Button(action: eraseSettings) {
 	VStack {
    SubView()
    Text("Erase")
    	.font(.caption)
  }
  	.padding()
}
```

对于需要警示用户的按钮，应当使用`role`参数，如警示用户精神删除的按钮：

```swift
Button("Delete", role: .destructive, action: delete)
```

在需要改变Button样式的地方，应当使用`.buttonStyle()`修饰符。例如常见的圆角长条灰底按钮：

```swift
HStack {
    Button("Sign In", action: signIn)
    Button("Register", action: register)
}
.buttonStyle(.bordered)
```

![borderedButtonStyle](https://docs-assets.developer.apple.com/published/c8c08c1104d95b8ed8f6d0e35cf017db/Button-4@2x.png)

#### Image

Image控件是SwitfUI中用于显示图片的控件。主要是使用方法有两种方式，其一是显示放在Xcode Project中Assets中的图片，其二是显示SF Symbols中的图片。

> [SF Symbols](https://developer.apple.com/sf-symbols/)是Apple提供的一套矢量图标，共有超过4000个。各种常用的图标都可以在其中找到，并且内置在所有Apple的OS中，都可以直接使用。我们建议优先使用SF Symbols中的图标。使用时应当遵守Apple使用规范。

如果是第一种情况，直接传入Assets中的图片名即可使用。如果是第二种情况，则传入`systemName`参数即可使用。

``` swift
// 使用Assets中的图片
Image("landscape_2")

// 使用SF Symbol中的图标
Image(systemName: "apple")
```

在使用Image控件时，图片会自动使用原始分辨率大小。若要调整大小，应当先使用`.resizable`()修饰符修饰，然后使用`.frame()`修饰符调整大小。

> 特别注意：当使用变量名来代指一个`Image()`实例时，命名上和使用上应当注意其与`UIImage()`实例的区分。
>
> ```swift
> var uiMyImage = UIImage(data: imageData)	// 这是一个UIImage类的实例，是一种数据类型对象
> // ...
> var myImage = Image(uiimage: uiMyImage)	//这是一个Image类的实例，是一种SwiftUI控件对象
> ```

#### AsyncImage

> iOS 15.0+ iPadOS 15.0+ macOS 12.0+ tvOS 15.0+ watchOS 8.0+ 可用

在用到位于网络中的图片时，我们建议使用最新的`AsyncImage`控件，而不是后台通过`URLSession`获取图片并解码成`UIImage`对象然后再传入`Image`控件显示的方式实现。使用`AsyncImage`控件将可以有效地减少代码量，并提高代码效率。该`View`通过一个共享的`URLSession`实例从一个URL加载图片并显示，且使用方法相当简单：

```swift
AsyncImage(url: URL(string: "https://example.com/icon.png"))
    .frame(width: 200, height: 200)
```

在图片未加载完毕前，SwiftUI会使用默认的占位符填充该区域。当然，你也可以自定义占位符，并调整加载出的图片大小以适应边框：

``` swift
AsyncImage(url: URL(string: "https://example.com/icon.png")) { image in
    image.resizable()
} placeholder: {
    ProgressView()
}
.frame(width: 50, height: 50)
```

> 注意：`AsyncImage`不能直接使用`resizable()`修饰符修饰，而应当将其用于修饰定义`AsyncImage`的外观的`content`闭包。

#### Label

Label是常见的“标志·说明文字”组合的一种控件。一般情况下，图标来自系统自带的`SF Symbols`图标库，当然你也可以使用自定义的图标：

```swift
// 使用SF Symbols图标库中的图标
Label("Lightning", systemImage: "bolt.fill")

// 使用自定义的图标
Label {
    Text(person.fullName)
        .font(.body)
        .foregroundColor(.primary)
    Text(person.title)
        .font(.subheadline)
        .foregroundColor(.secondary)
} icon: {
    Circle()
        .fill(person.profileColor)
        .frame(width: 44, height: 44, alignment: .center)
        .overlay(Text(person.initials))
}
```

**如果是应当使用`Label`的地方，应当优先使用`Label`，而不是`HStack` `Image` `Text`等控件的组合。**

#### List

List即列表，是一种特殊的纵向排列的控件容器。通常在一组相同控件的情形下使用。在适合的情形下，应当优先使用`List`，而不是简单的使用`VStack`来排列。

在基础的使用方法上，`List`与`VStack`类似。但是`List`同时还支持多种样式以适应不同情况。例如，在`.toolbar()`修饰符中传入`EditButton()`的`View`即可启用编辑模式。或者，使用`.refreshable{}`修饰符即可定义列表支持刷新的UI和执行的代码。又或者，`List`常常搭配`Section`一起使用。这样可以将一个`List`分为若干段，并且加上段说明信息。此外，还可以使用`.listStyle(.sidebar)`修饰符，使用`List`的`Sidebar`形式。在这种形势下，同一个`Section`下的内容将可以折叠，适合在`Sidebar`的场景下使用。

#### NavigationView

`NavigationView`将在iOS 16之后被废弃。从iOS 16开始，应当使用`NavigationStack`和`NavigationSplitView`来代替`NavigationView`。

#### ScrollView



### 修饰符使用

### 设计美学

## Xcode与软件工程

### 版本号

### 文件与文件夹的管理

### 第三方库

### Git与代码仓库

### readme.md 自述文档

### 版本更新记录


