
None 是NoneType資料型態的唯一值
***
函數在沒有返回值時,回傳None值
***
函數只有在被呼叫時才會執行
***
串列的**索引足標**可以為負數,但最大仍不超過串列中的個數
`spam=['a','b','c','d','e']
> >spam[-5]='a'
> >spam[-6],IndexError: list index out of range`
***
串列的切片spam=[1:4]可取得串列中部分值,本例取值範圍從0~3足標的值,不含結尾足標的值
***
串列可以用"+"或"*"作運算,連接或複製,用"del"刪除個別或整個串列值
***
在迴圈中使用串列
`for i in range(4):
   print(i)`
等效於
`for i in range[0,1,2,3,4]:
   print(i)`
***
in 和 not in 運算子是判斷某個值是否在串列裡,用xxx (not )in 串列名[]表示 
***
串列可以多重指定值到多個變數,但變數的數目必須跟串列的長度一樣,如:cat=['fat','orange','loud'] size,color,disposition=cat
***
增強型陳述句:spam=spam+1等效於spam+=1,以此類推-*/%運算子操作
***
元組(tuple)是不可變資料型態的串列,用xxx=(1,'tuple',3)表示,用tuple可使Python得到比使用串列的程式還要更快
***
list()和tuple()可以交換資料型態,如tuple([])=()#將串列轉成元組,list(())=[]#將元組轉成串列
***
In the shell, you can't execute more than one statement at a time:
 x = 5
y = 6
SyntaxError: multiple statements found while compiling a single statement
>>> x = 5
>>> y = 6
>>>
***
串列變數是儲存串列的"參照位置"而不是串列的值,故若令A串列=B串列,則A跟B的串列參照位置相同,值也一樣,函數呼叫傳入的串列參數及串列的參照位址
***
若要複製串列的直到不同參照位置,可使用串列的copy()模組
***
元組(tuple)是用()表示,與串列不同之處在於其儲存的資料不能修改,但可以數個tuple可用'+'串接成單一tuple,若儲存的值只有1個時,用(50,)表示.
***
就是字典和串列、元组在構建上有所不同。列表是方括號 []，元组是圓括號()，字典是花括號{}
