<!--
Item:    caffe::Blob
Type:    Class
Version: V0.1.0
-->
# caffe::Blob
[`caffe::Blob<T>`官方文档][blob-ref]

Blob是一个容器模板，
用于向Layer，Net，和Solver传递参数和数据。

### 依赖
+ `caffe::SyncedMemory`

### 实现
+ [`blob.hpp`][blob-hpp]
+ [`blob.cpp`][blob-cpp]

## 构建函数、初始化与能存管理
在稍古老的Caffe版本中，`caffe::Blob<T>`在逻辑上是一个由
`{num, channals, height, width}`四个维度定义的高维数组；

在比较新的Caffe版本中，`caffe::Blob<T>`实现为一个更通用的高维数组结构，最高支持32个维度数。
新的`caffe::Blob<T>`中，`caffe::Blob<T>::Reshap(const std::vector<int>&)`
承担了与内存调整、分配有关的所有实质性工作。

内存分配只在已分配空间小于目标大小的时，
通过`std::shared_ptr<caffe::SyncdMemory>::reset`进行，不保留旧数据。

## 属性访问
旧版本的`caffe::Blob<T>::Reshape(const int, const int, const int, const int)`和
`caffe::Blob<T>::Blob(const int, const int, const int, const int)`都泛化来最终使用
`caffe::Blob<T>::Reshape(const std::vector<int>&)`实现。

`caffe::Blob<T>`本身没有拷贝构造函数，但有`caffe::Blob<T>::CopyFrom(const &Blob<T>)`
没有数据的引用访问。

## 数据访问
为了保证（一定程度上的）向下兼容，现在可以使用`legacy shape accessor`系列的方法：

+ `caffe::Blob<T>::num()`
+ `caffe::Blob<T>::channals()`
+ `caffe::Blob<T>::height()`
+ `caffe::Blob<T>::width()`

访问`caffe::Blob<T>`实例的维度。

## 数值方法
`caffe::Blob<T>`支持对`data`和`diff`计算L1范式、L2范式、数乘(Scale)，
作为成员函数模板实现：

+ `<T> caffe::Blob<T>::asum_data`
+ `<T> caffe::Blob<T>::asum_diff`
+ `<T> caffe::Blob<T>::sumsq_data`
+ `<T> caffe::Blob<T>::sumsq_diff`
+ `<T> caffe::Blob<T>::scale_data`
+ `<T> caffe::Blob<T>::scale_diff`

它们`int32_t`和`uint32_t`的特化版本暂未实现；
`float`和`double`的特化版本由Caffe的数学库支持；
使用其他特化会导致当前翻译单元编译失败。

## 空间开销
每个`caffe::Blob<T>`实例需要通过`std::shared_ptr<caffe::SyncdMemory>`
维持两个规模相同的高维数组`data`和`diff`。

即使用`caffe::Blob<T>::SharedData`或者`caffe::Blob<T>::ShareDiff`共享数据，
依然需要在对象构件的时候先开创对应大小的内存空间再行释放。

[blob-ref]: http://caffe.berkeleyvision.org/doxygen/classcaffe_1_1Blob.html
[blob-cpp]: https://github.com/BVLC/caffe/blob/master/src/caffe/blob.cpp
[blob-hpp]: https://github.com/BVLC/caffe/blob/master/include/caffe/blob.hpp
