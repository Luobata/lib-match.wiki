1. match.parse

### 映射普通字段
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

### 映射对象属性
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

### 映射字段带有默认值
```
    let params = {
        title: 'title',
        id: 1
    };

    // 映射带有默认值
    let data = match.parse(params, {
        title: '$${{title}} || 123', // 默认值为number类型 123
        id: '$${{id}} || "123"' // 默认值为string类型 123
    });
```

### 映射入口为数组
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

### 映射返回数组/对象数组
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

2. match.config

### 映射function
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

    // 映射枚举值
    params = {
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

    data = match.parse(params, {
        typeId: '$${{type}}',
        typeName: function (data, format) {
            return format(enumConf.typeOptions, this.typeId, 'id', 'name');
        },
        typeNameAgain: (data, format) => format(enumConf.typeOptions, data.type, 'id', 'name') // es6
    });
```
