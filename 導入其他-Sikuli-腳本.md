```
SikuliX 使用 Python，但內部使用的解釋器是 Jython（在語言等級 2.5 上功能相容）。
Jython 是基於 Java，無法匯入基於 C 的 Python 內容，例如 win32api。
```

### 執行外部 python 程式
```
import subprocess

# 指定Selenium脚本的路径
selenium_script_path = "/path/to/your/selenium/script.py"
#selenium_script_path = r"\path\to\your\selenium\script.py"  # windows

# 使用subprocess来运行Selenium脚本
subprocess.call(["python", selenium_script_path])
```

P.S sikilux 中，直接使用 selenium 會出錯，要用外部呼叫的方式執行selenium程式

http://doc.sikuli.org/globals.html#importing-other-sikuli-scripts-reuse-code-and-images

***
### 導入其他 Sikuli 腳本

* 引入範例 ( 不用加附檔名，範例為同一層)

```
# supposing there is a myLib.sikuli
import myLib

# supposing myLib.sikuli contains a function "def myFunction():"
myLib.myFunction() # makes the call
```

***

* 先決條件：

包含要匯入的 .sikuli 的目錄/資料夾必須位於sys.path中（請參閱下文：用法）

導入時，Sikuli 會自動在同一目錄中尋找其他 Sikuli 腳本

您匯入的腳本必須包含（建議：作為第一行）以下語句：from sikuli import *（這是 Python 環境了解 Sikuli 類別、方法、函數和全域名稱所必需的）

* 用途：

將Sikuli模組的路徑新增至 **sys.path**（從X-1.0rc3開始：**如果要匯入的模組與主腳本在同一目錄中，請跳過此步驟**。）

**僅使用 .sikuli 的名稱導入它**。例如，**要導入 a_module.sikuli，只需寫import a_module**。

此範例包含避免重複輸入的建議：

```
# an example - choose your own naming
# on Windows
myScriptPath = "c:\\someDirectory\\myLibrary"
# on Mac/Linux
myScriptPath = "/someDirectory/myLibrary"

# all systems
if not myScriptPath in sys.path: sys.path.append(myScriptPath)
```
在同一層目錄，不用 append 目錄至 sys.path
```
# supposing there is a myLib.sikuli
import myLib

# supposing myLib.sikuli contains a function "def myFunction():"
myLib.myFunction() # makes the call
```