LuaVar是sluaunreal提供的用于包装任何lua值的对象。经常用于c++和lua交互，了解这个对象的使用，可以大大加快开发效率。



## 得到lua运行环境的数据

通过LuaState.get(const char * key)方法可以返回任何lua运行环境的数据, key支持多级数据访问，例如：

```c++
LuaVar v = state.get("sometable.somemember.value");
```

这样就返回了sometable.somemember.value的值，v就是LuaVar，他可以是任何值，甚至nil。

我们可以通过v.isValid()来判断v是否是一个有效值，也可以通过LuaVar提供的快捷方法来判断它的类型：

```c++
bool isNil() const;
bool isFunction() const;
bool isTuple() const;
bool isTable() const;
bool isInt() const;
bool isNumber() const;
bool isString() const;
bool isBool() const;
bool isUserdata(const char* t) const;
bool isLightUserdata() const;
bool isValid() const;
Type type() const;
```

## 数据转换

LuaVar可以包装任何lua值，但是在c++里，我们需要一个确定的值来书写代码，这个时候我们需要根据其类型转换为对应的c++类型，LuaVar提供了对应的方法：

```c++
int asInt() const;
int64 asInt64() const;
float asFloat() const;
double asDouble() const;
const char* asString() const;
bool asBool() const;
void* asLightUD() const;
template<typename T>
T* asUserdata(const char* t) const;
```

需要注意的是，任何asXXX函数都假定luavar是对应的数据类型，如何试图转换的数据类型与luavar本身的类型不符，则会崩溃。

特别介绍一下castTo函数，这是一个泛型函数，会根据泛型类型转换为任何具备check的数据类型

```c++
template<class R>
inline R castTo();
```

## 访问table

table是lua提供的重要数据类型，他表示一个集合或者容器，我们经常需要和table打交道，slua提供了完善的table访问接口。

### 得到数据

```c++
// 按照数组访问方式，读取对应index的数据，支持table和tuple
LuaVar getAt(size_t index) const;

// 泛型版本
template<typename R>
R getAt(size_t index) const;

// 按照hash表方式，读取对应key的数据
template<typename R,typename T>
R getFromTable(T key) const;
```

### 设置数据

```c++
// 按照数组访问方式，设置数据，如果pos==-1，则相当于push_back
// 否则 相当于 t[pos] = v，t就是当前luavar
template<typename T>
void setAt(T v,int pos=-1);

// 按照hash表方法方式，设置数据，相当于 t[k]=v
template<typename K,typename V>
void setToTable(K k,V v) 
```

### 返回元素个数

```c++
// 如果luavar指向table，count 函数返回table的元素个数，仅考虑数组数据部分
// 如果luavar执行tuple，count 函数返回tuple的元素个数
size_t count() const;
```

### 迭代

为了方便在c++代码里迭代lua table，slua提供了next函数，具体参考下面的例子：

```c++
// 定义遍历需要的key和value
slua::LuaVar key,value;
// 如果t(对应的table)还有数据，next返回true，并返回key和value，否则返回false
// next的遍历会同时考虑数组部分和hash表部分
while(t.next(key,value)) {
    slua::Log::Log("for each table %s,%s",key.toString(),value.toString());
}
```

### 访问tuple

在slua里，tuple是指函数返回的多个返回值，slua会把多个返回值包装为luavar，提供类似table访问的接口，访问多个返回值。上面提到的访问table的接口，部分支持tuple，他们是:

```c++
LuaVar getAt(size_t index) const;
size_t count() const;
```

tuple不支持set函数，也不支持遍历。

### 函数调用

LuaVar也可以表示一个函数，如果它是一个函数，则可以通过call方法调用这个lua函数，通常LuaVar会作为lua的回调函数被c++侧保存下来，等待回调发生时调用。

```c++
// 调用lua方法，并传入参数，返回LuaVar
template<class ...ARGS>
LuaVar call(ARGS&& ...args);

// 调用lua方法，并传入参数，同时返回指定类型的返回值
template<class RET,class ...ARGS>
RET call(ARGS&& ...args);

// 调用lua方法，n为预先push的参数个数，返回LuaVar        
inline LuaVar callWithNArg(int n);
```

