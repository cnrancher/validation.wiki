
参考 [Typescript 代码规约](https://jmfe.gitee.io/jm-fe/standard/cli/tslint.html)

## 命名
1. 类型命名、枚举、类名使用大驼峰法命名。
2. 函数、函数参数、属性名、变量名使用小驼峰法命名
3. 全局变量和常量全部大写
4. 尽可能使用单词完成拼写命名
5. pageobject封装的类的文件命名xx-xx-xx.po.ts命名
6. testcase的用例文件命名使用文件命名xx-xx-xx.spec.ts命名

## 注释
1. 对e2e.ts定义下的函数,使用`/** */`的方式在函数体的上方注释函数，需要满足三点要求
- 解释函数的作用
- 解释参数的意义
- 举例使用函数

例如
```
/**
* 通过UI实现用户登录.
* @param username : 用户的名字
* @param password : 用户的密码
* @example
*    cy.login("name","password")
*/
login(username: string, password: string): void;
```

2. 封装的类文件xx.po.ts中的类函数,使用`/** */`的方式在函数体的上方注释函数，只需要解释函数的作用即可
3. 函数体或者用例中的代码，可以使用`//`注释进行步骤的介绍






