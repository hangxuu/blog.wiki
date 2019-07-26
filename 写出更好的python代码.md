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
``` python
>>> foo is bar
>>> True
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
``` python
>>> foo is bar
>>> False
```
这里的原理是：**参数的默认值，只会在程序加载模块并读到本函数的定义时评估一次。因此默认值是函数对象的属性。** 而不是每次函数调用都执行。也就是说，包含这个函数的模块一旦加载进来，参数的默认值就固定不变了。对于此例而言，凡是没有指定default参数的函数调用，都是操作同一个默认的dict。
``` python
# 我们可以验证一下，执行以上未修改默认值为None时的程序，然后查看decode函数的__defaults__参数
>>> decode.__defaults__
>>> ({'stuff': 5, 'meep': 1},)
# 可见，默认值是函数对象的属性。
```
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

### 3，不要滥用try/except块
我看过很多人写的代码，一进函数体就try，然后在函数末尾except，或者稍微好点，只把一大部分而不是全部代码包到try/except块里。
大概类似这样：
```python
def run(example_list):
    try:
        item = example_list[0]
        item += 1
        # code to process item and other codes
        ...
        ...
    except Exception as e:
        logger.error(e)
```
这样程序跑起来基本上不会崩，但同时也失去了异常处理的意义。很多人只要程序正常结束了，就不会去看日志。更何况多进程的程序一旦跑起来日志基本上就乱的不能看了，所以即使去看日志，想找到error也是难上加难。

那么应该怎么做呢？

“尽早暴露错误”原则，如果程序要崩溃，那就让它尽早崩溃，然后修改bug，提高质量。具体到代码中，还是以上面例子为例：
```python
def run(example_list):
    try:
        item = example_list[0]
    except Exception as e:
        logger.error(e)
    else:
        item += 1
        # code to process item and other codes
        ...
        ...
```
把确定不会出错的代码转移至else子句。try中只放可能会引发异常的语句。这样，当错误发生时，就能更快的定位到错误的位置。特别是try里面有多条可能会引发异常的语句时（上例只写了一条），应该把它们分开，使每个try中只含一条可能会引发异常的语句。

### 4，避免使用迭代器做参数
``` python
def get_beta(training_data):
    xs = [x for (x, _) in training_data]
    ys = [y for (_, y) in training_data]
    mean_x = sum(xs) / len(xs)
    mean_y = sum(ys) / len(ys)
    ...
    ...
```
以上面代码为例，上一步是：``training_data = zip(size, price)`` 生成的training_data，所以training_data是一个迭代器，运行这个函数会导致ZeroDivisionError错误，因为迭代器在第一个列表推导式那已经耗尽了。所以ys是一个空列表。。。

这类错误一般不好排查，因为它不报错！（这里报错是因为除零了，可如果不除零呢？程序就会输出奇怪的结果）所以最好的方法就是不用迭代器做参数。改用可迭代的容器类型（如list）。

**只需自己的类把__iter__方法实现为生成器，该类就成了一个可迭代的容器类。**

修改上面函数，使其接受一个可迭代的容器类为参数，如果参数是迭代器，则抛出TypeError异常。
``` python
def get_beta(training_data):
    if iter(training_data) is iter(training_data):
        raise TypeError("Must supply a container")
    xs = [x for (x, _) in training_data]
    ys = [y for (_, y) in training_data]
    mean_x = sum(xs) / len(xs)
    mean_y = sum(ys) / len(ys)
    ...
    ...
```
这样，如果程序抛出TypeError，则可以使用``data = list(training_data)``制作一份列表，以供后面多次迭代使用。或者可以直接修改参数为可迭代的容器类型。

### 5，不要在程序中使用文件相对路径
这个例子可能不是很好帖，先说结论。**在函数调用的过程中，当前路径.代表的是被执行的脚本文件的所在路径**。也就是说，执行不同的脚本文件，对同一相对路径的解析会出现不同的结果！！

项目的目录树如下图，同级目录已用相同颜色标出。

![目录树](https://github.com/hangxuu/blog/blob/master/path_1.png)

E:\test_dir\test_path\codes\read_file.py 文件如下：
``` python
import os

file_path = '../data/hello.txt'
print(os.path.abspath(file_path))
with open(file_path, 'r') as f:
    for line in f:
        print(line)
```
我在这个脚本中使用了文件相对路径。

直接运行这个脚本，``print(os.path.abspath(file_path))`` 的输出是 ``E:\test_dir\test_path\data\hello.txt``。

运行 ``E:\test_dir\a_test_file.py``文件（该文件只有一句``from test_path.codes import read_file``），``print(os.path.abspath(file_path))`` 的输出是 ``E:\data\hello.txt``。

可见，相对路径的解析会根据执行脚本的不同而不同。如上例，程序自然会报 ``FileNotFoundError``，但如果你的项目所有使用这个相对路径的脚本都在同一目录下，或者运气好目录的深度相同，那就不会报错，而会成为一个隐形的bug。

解决方法：
修改 E:\test_dir\test_path\codes\read_file.py 文件如下：
``` python
import os

file_abs_path = os.path.abspath(__file__)
file_path = os.path.join(os.path.dirname(os.path.dirname(file_abs_path)), 'data', 'hello.txt')
print(file_path)
with open(file_path, 'r') as f:
    for line in f:
        print(line)
```
``file_abs_path = os.path.abspath(__file__)`` 会得到当前脚本（该行程序所在脚本）的绝对路径，然后用 ``os`` 模块提供的方法一步步去寻找所需文件。这样虽然写起来是麻烦了一些。但可以解决路径解析问题，而且还做到了跨平台兼容。