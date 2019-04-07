### 1，用None替换动态默认值
先来看一个例子：从json格式的数据中载入dict数据，若解码数据时失败，则默认返回空的dict。
```python
def decode(data, default={}):
    try:
        return json.loads(data)
    except ValueError:
        return default
```
可是，执行程序会发现结果和我们想象中的并不一样。
```python
if __name__ == "__main__":
    foo = decode('bad data')
    foo['stuff'] = 5
    bar = decode('also bad')
    bar['meep'] = 1
    print("foo: ", foo)
    print("bar: ", bar)
```
执行以上示例程序，结果如下：
```python
foo:  {'stuff': 5, 'meep': 1}
bar:  {'stuff': 5, 'meep': 1}
```
由此可知，在两次调用中，它们引用了同一个dict，但这并不是我们想要的效果。我们想要的是foo和bar是两个不同的dict，每个dict里有一对键和值。用None做默认值可以实现我们想要的功能。将decode函数修改如下：
```python
def decode(data, default=None):
    if default is None:
        default = dict()
    try:
        return json.loads(data)
    except ValueError:
        return default
```
现在执行上面的示例代码，结果为：
```python
foo:  {'stuff': 5}
bar:  {'meep': 1}
```
这里的原理是：_参数的默认值，只会在程序加载模块并读到本函数的定义时评估一次。_ 而不是每次函数调用都执行。也就是说，包含这个函数的模块一旦加载进来，参数的默认值就固定不变了。对于此例而言，凡是没有指定default参数的函数调用就都是操作的同一个默认的dict了。

因此，对于{}或[]这种动态的值，应该把形式上的默认值写为None，并在函数的文档字符串里面描述该默认值所对应的实际行为。