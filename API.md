# new wiki page
[new wiki page](https://luobata.github.io/luobata-wiki/lib-match-wiki/match-parse.html)

# match 映射
```
/**
 * @description match字段映射转换函数
 * @params * params {object|Array} 用于转化的数据对象或数组
 * @params * matchObj {object|Array} 用于转化的规则对象或数组
 */
match.parse(params, matchObj);

/**
 * @description match字段映射转换函数
 * @params * params {object|Array} 用于转化的数据对象或数组
 * @params * matchObj {object|Array} 用于转化的规则对象或数组
 * @params * tmpConfig {object} 临时的config配置 只对本次转化有效
 */
match.parseConfig(params, matchObj, tmpConfig);
```

### etc:
1. 映射普通字段
```
const match = import 'lib-match';

let params = {
    title: 'title'
};

// 映射普通字段
let data = match.parse(params, {
    title: '$${{title}}',
    msg: 'this is string'
});
```

2. 映射对象属性
```
let params = {
    title: 'title',
    data: {
        city: '北京市',
        province: '北京'
    }
};

// 映射普通字段
let data = match.parse(params, {
    title: '$${{title}}',
    data: {
        city: '$${{data.city}}',
    pro: '$${{data.province}}'
}
});
```

3. 映射字段带有默认值
```
let params = {
    title: 'title',
    id: 1
};

// 映射带有默认值
let data = match.parse(params, {
    title: '$${{title}} || 123', // 默认值为number类型 123
    id: '$${{id}} || "123"', // 默认值为string类型 123
    name: '$${{name}} || []', // 默认值为数组类型 数组类型暂时只能空数组
    value: '$${{value}} || {}', // 默认值为对象类型 数组类型暂时只能空对象
});
```

4. 映射入口为数组
```
let params = [
    {
        code: 200,
        msg: 'ok',
        data: [1, 2, 3]
    },
    {
        code: 500,
        msg: 'error',
        data: [4, 5, 6]
    }
];

let data = match.parse(params, {
    code: '${0.code}',
    msg: '${1.msg}',
    data: function (data) {
        return data[0].data.concat(data[1].data); // [1, 2, 3, 4, 5, 6]
    }
});
```

5. 映射返回数组/对象数组
```
let params = {
    code: 200,
    msg: 'success',
    data: [
        {
            id: 1,
            type: 'a'
        },
        {
            id: 2
        }
    ]
};

// 映射对象数组 结果返回对象
let data = match.parse(params, {
    code: '$${{code}}',
    msg: '$${{msg}}',
    data: ['data', {
        id: '$${{id}}',
        title: 'string',
        type: "$${{type}} || 'abc'"
    }]
});

params = [
    {
        id: 1,
        type: 'a'
    },
    {
        id: 2
    }
];

// 直接映射数组 结果返回数组
data = match.parse(params, [{
    id: '$${{id}}',
    title: 'string',
    type: "$${{type}} || 'abc'"
}]);

params = {
    data: [
        {
            id: 1,
            type: 'a'
        },
        {
            id: 2
        }
    ]
};
// 映射 params.data 结果返回数组
data = match.parse(params, ['data', {
    id: '$${{id}}',
    title: 'string',
    type: "$${{type}} || 'abc'"
}]);
```

6. 映射function
```
let params = {
    pid: 2,
    id: 3
};

// 映射 function
let data = match.parse(params, {
    pid: 1,
    id: function (data) {
        // this 指向自身 data 指向params
        return data.pid + data.id + this.pid; // 6
    }
});
```

7. 映射带有临时config
```
params = {
    pid: 1,
    id: 2,
    cityId: 2
};
data = match.parseConfig(params, {
    id: '$${{ID}}',
    pid: '$${{pid}}'
}, {
    autoComplete: true,
    filterUndefined: false
});
expect(data).to.be.eql({
    id: undefined,
    pid: 1,
    cityId: 2
});

data = match.parse(params, {
    id: '$${{id}}'
});
expect(data).to.be.eql({
    id: 2
});

data = match.parseConfig(params, {
    id: '$${{id}}',
    pid: '$${{pid}}'
}, {
    ignoreTokenKey: ['id']
});

expect(data).to.be.eql({
    id: '$${{id}}',
    pid: 1
});

data = match.parse(params, {
    id: '$${{id}}'
});
expect(data).to.be.eql({
    id: 2
});
```

**8. 映射带有类型转换**
```
// boolean 布尔值 'true' 转化为true 'false'转化为false
// Boolean 布尔值 对转化后的值强制类型转换 !!(变量)
// int 数值值 parseInt(x, 10);
// float 书纸值 parseFloat(x, 10);
// string 字符串值 x.toString();
let params = {
    pid: 'false',
    name: 1,
    id: '2',
    city: 1,
    district: '1.56'
};
let data = match.parse(params, {
    pid: '(boolean)$${{pid}}', // false
    Pid: '(Boolean)$${{pid}}', // true
    name: '(Boolean)$${{name}}', //true
    id: '(int)$${{id}}', // 2
    city: '(string)$${{city}}', // '1'
    dis: '(float)$${{district}}' // 1.56
});

data = match.parse([params], {
    pid: '(boolean)${0.pid}', // false
    Pid: '(Boolean)${0.pid}', //true
    name: '(Boolean)${0.name}', //true
    id: '(int)${0.id}', // 2
    city: '(string)${0.city}', // '1'
    dis: '(float)${0.district}' //1.56
});

params = [
    {
        id: 1,
        type: 2
    },
    {
        id: 2
    }
];
data = match.parse(params, [{
    id: '(string)$${{id}}',
    title: 'string',
    type: "$${{type}} || 'abc'"
}]);
```

# match 注册/修改/删除额外函数
```
/**
 * @description 注册全局函数
 * @params * fn {Function|Array<Function>} 注册的全局内容，可以是函数或者函数数组
 * @params * name {string} 注册的函数关键字，用于update remove识别
 */
match.register(fn, name);

/**
 * @description 更新全局函数
 * @params * fn {Function|Array<Function>} 注册的全局内容，可以是函数或者函数数组
 * @params * name {string} 更新的函数关键字
 */
match.update(fn, name);

/**
 * @description 删除全局函数
 * @params * name {string} 删除的函数关键字
 */
match.remove(name);
```
### etc:
```
// 映射枚举值
let params = {
    type: 1
};

const enumConf = {
    typeOptions: [
        {
            id: 1,
            name: 'one'
        },
        {
            id: 2,
            name: 'two'
        }
    ]
};

let format = function (options, id, key, value) {
    let k = '';

    for (let i of options) {
        if (i[key] === id) {
            k = i[value];
        }
    }

    return k;
};

match.register(format, 'format');

let data = match.parse(params, {
    typeId: '$${{type}}',
    typeName: function (data, format) {
        return format(enumConf.typeOptions, this.typeId, 'id', 'name');
    },
    typeNameAgain: (data, format) => format(enumConf.typeOptions, data.type, 'id', 'name') // es6
});

// 测试register为一个数组
match.register([format], 'format');
data = match.parse(params, {
    pid: 1,
    id: function (data, format) {
        // this 指向自身 data 指向params
        return data.pid + data.id + this.pid + format.b();
    }
});
```
2. update 函数
```
// 测试update
let format = {
    a: function () {
        return 11;
    },
    b: function () {
        return 22;
    }
};
match.update(format, 'format');

let data = match.parse(params, {
    pid: 1,
    id: function (data, format) {
        // this 指向自身 data 指向params
        return data.pid + data.id + this.pid + format.b();
    }
});
```
3. remove 函数
```
// 移除format 抛出异常
match.remove('format');
var data = match.parse(params, {
    pid: 1,
    id: function (data, format) {
        // this 指向自身 data 指向params
        return data.pid + data.id + this.pid + format.b();
    }
});
```


# match 全局config
**请谨慎修改全局config，一旦修改全局生效，建议控制改变全局config的入口，以免多人开发的过程中因为全局config的变化造成的影响**
```
// 默认config
let config = {
    filterUndefined: true, // 过滤undefined
    filterNull: true, // 过滤null
    autoComplete: false, // 自动补全
    ignoreTokenKey: [] // 忽略解析的key
};
```
filterUndefined: match完如果是undefined则忽略该字段
filterNull: match完如果是null则忽略该字段
autoComplete: 自动补全原对象与目标对象下字段名相同的值
ignoreTokenKey: 忽略关键字，命中关键字的key不进行匹配

```
/**
 * @description 修改全局config配置 修改后全局生效
 * @params * object {object} 对应修改的config
 */
match.config(object);
```

### etc:
1. 修改默认的config
```
// 修改默认config
let params = {
    pid: 1,
    id: 2
};

match.config({autoComplete: true});
let data = match.parse(params, {
    id: '$${{id}}'
});
// {id: 2, pid: 1}
```
