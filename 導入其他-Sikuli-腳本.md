http://doc.sikuli.org/globals.html#importing-other-sikuli-scripts-reuse-code-and-images

* 先決條件：

包含要匯入的 .sikuli 的目錄/資料夾必須位於sys.path中（請參閱下文：用法）

導入時，Sikuli 會自動在同一目錄中尋找其他 Sikuli 腳本

您匯入的腳本必須包含（建議：作為第一行）以下語句：from sikuli import *（這是 Python 環境了解 Sikuli 類別、方法、函數和全域名稱所必需的）

* 用途：

將Sikuli模組的路徑新增至 **sys.path**（從X-1.0rc3開始：**如果要匯入的模組與主腳本在同一目錄中，請跳過此步驟**。）

**僅使用 .sikuli 的名稱導入它**。例如，**要導入 a_module.sikuli，只需寫import a_module**。

此範例包含避免重複輸入的建議：

```
# 範例 - 選擇您自己的命名
# 在 Windows 上
myScriptPath  =  "c: \\ someDirectory \\ myLibrary" 
# 在 Mac/Linux 上
myScriptPath  =  "/someDirectory/myLibrary"

# 所有系統
（如果 不是 sys中的myScriptPath） 。路徑：系統. 路徑。附加（myScriptPath ）  

# 假設有一個 myLib.sikuli 
import  myLib

# 假設 myLib.sikuli 包含一個函數 "def myFunction():" 
myLib 。myFunction ()  # 進行調用
```