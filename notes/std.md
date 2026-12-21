#### std::sort

#### std：：vector

[[c++#vector]]

std：：optional<类名>，表示可以包含值的类型

#### std::clamp(表达式，下限，上限)
```C++
const double k = std::clamp(t_ac / t_ab, 0.0, 1.0);
```
将表达式的值约束在范围之内，超过上限就返回上限，反之也是，如果合规就返回原值
