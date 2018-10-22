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

# 数据转换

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
T* asUserdata(const char* t) const {
    auto L = getState();
    push(L);
    UserData<T*>* ud = reinterpret_cast<UserData<T*>*>(luaL_testudata(L, -1, t));
    lua_pop(L,1);
    return ud?ud->ud:nullptr;
}
```

需要注意的是，任何asXXX函数都假定luavar是对应的数据类型，如何试图转换的数据类型与luavar本身的类型不符，则会崩溃。



<待续>