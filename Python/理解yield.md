# 理解yield

python 函数中有yield就变成生成器(可以简单理解为该函数会返回一个迭代器)。  
调用有yield关键字的函数会返回生成器器，调用生成器的next()方法或者循环(自动调用next())时获取生成器的返回值，并使函数暂停在该行，再次调用next()或者send()时会在刚才暂停行下一行开始往下执行，即简单理解为next或者send遇到yield返回yield后的表达式值再次调用则从该行往下执行到下一个yield，此时如果已经结束抛出StopIteration异常，否在继续返回迭代下一个值。  

例子1，分析流程：  
```python
# encoding:UTF-8


def g():
    print ("1")
    x = yield 'hello'
    print ('first')
    print ('2','x=',x)
    y = 5 + (yield (x + 2))
    print ('3','y=',y)
    yield y+2
    print ('end')


f = g()
print (next(f))      #返回hello 暂停在第六行
print (f.send(5))     #返回(x + 2)，传参数5给x ,从第七行开始往下执行，暂停在第八行
print (f.send(2))     #返回y+2,传参数2 给(yield (x + 2)),从第九行开始往下执行，暂停在第十行
#为了证明是下面的next(f) 抛出异常 try在此处
try:
    next(f)            #迭代已经结束，抛出StopIteration异常，从第十一行开始往下执行
except StopIteration:
    print ("抛出StopIteration异常")
```
输出：  
```
1
hello
first
2 x= 5
7
3 y= 7
9
end
抛出StopIteration异常
```
例子2，斐波那契数列：  
```python
# encoding:UTF-8
import sys


def fibonacci(n):  # 生成器函数 - 斐波那契
    a, b, counter = 0, 1, 0
    while True:
        if (counter > n):
            return
        yield a
        a, b = b, a + b
        counter += 1
        print ("b=%d" % b)


f = fibonacci(10)  # f 是一个迭代器，由生成器返回生成
i = 0
while True:
    try:
     print ("a=%d" %next(f)),
except StopIteration:
 sys.exit()
```
输出：  
```
a=0 b=1
a=1 b=2
a=1 b=3
a=2 b=5
a=3 b=8
a=5 b=13
a=8 b=21
a=13 b=34
a=21 b=55
a=34 b=89
a=55 b=144
```


