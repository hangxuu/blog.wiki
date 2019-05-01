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
这里的原理是：_参数的默认值，只会在程序加载模块并读到本函数的定义时评估一次。_ 而不是每次函数调用都执行。也就是说，包含这个函数的模块一旦加载进来，参数的默认值就固定不变了。对于此例而言，凡是没有指定default参数的函数调用，都是操作同一个默认的dict。

因此，对于{}或[]这种动态的值，应该把形式上的默认值写为None，并在函数的文档字符串里面描述该默认值所对应的实际行为。

### 2，尽量避免多分支返回，特别是多层if（两层以上）嵌套的情况
还是来看个例子。下面函数的功能是完善省市信息，如果 _utype_ 是 _c_，说明 _city_or_prov_ 是城市，如果为 _p_，则为省份。如果不传 _utype_，则直接返回 _city_or_prov_ 参数。
```python
def add_suffix(city_or_prov, utype=None):
    if utype == 'c':
        if city_or_prov[-1] != u'市':
            return city_or_prov + u'市'
    elif utype == 'p':
        if city_or_prov[-1] != u'省':
            return city_or_prov + u'省'
    else:
        return city_or_prov
```
大家能看出上面函数有什么问题吗？如果传入 _('上海', 'c')_，那么返回 _上海市_ 。没有问题。传入 _('陕西', 'p')_ 也不会有问题。可是如果传入 _('上海市', 'c')_，这时程序会返回None！！因为程序进入第一个if后不满足第二个if条件，而后续也没有相应代码，所以程序直接返回默认值None。python不要求返回值类型必须一致，甚至可以不返回值，但我们在享受这种灵活性的同时要警惕不要制造隐含的bug。

修改的方法是使用单一return语句。上例修改如下：
```python
def add_suffix(city_or_prov, utype):
    if utype == 'c':
        if city_or_prov[-1] != u'市':
            city_or_prov = city_or_prov + u'市'
    elif utype == 'p':
        if city_or_prov[-1] != u'省':
            city_or_prov = city_or_prov + u'省'

    return city_or_prov
```
_if语句中修改变量后不要直接返回，而是统一赋给一个变量，在函数末尾进行返回。_

提出这个建议的原因是，一层if的话，我们往往能够记得写相应的else，可一旦if嵌套超过一层，我们就很容易忽略写对应的else子句。此时应该使用单一return语句，而不要在各个分支内分别return。